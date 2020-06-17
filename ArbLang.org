#+TITLE: Arblang
* High-level goals
- Declarative/functional semantics
  - No side-effects in updates.
  - No direct modification of state variables and global states.
- Separation of concerns
  - separation of mechanism state update and external interaction
  - compositional mechanisms
  - separation of state update into multiple, clearly defined blocks
-

* Designing Top-Down
We have seen Im, HH, and some more. Consider ~Im~, it is essentially a function
of this type
#+begin_example
Im: (temperature T, voltage U, parameter gbar, ion K+, state Im) -> (ion K+, state Im)
#+end_example
Making this a bit more abstract by writing a general mechanism ~M~
#+begin_example
M: (globals, parameters, ions, state) -> (ions, state)
#+end_example
actually, ~ions~ is a less than ideal term, since there might be neutral things around.
#+begin_example
M: (parameters, globals, species, state) -> (species, state)
#+end_example

The modelling of ~M~ as a single function is also not ideal. The backend needs
at least two entry points, currently ~nrn_current~ and ~nrn_state~, but these
are semantically disjoint, too.
#+begin_example
M: parameters -> ((globals, species, state) -> state,
                  (globals, species, state) -> species)
#+end_example

We define the following building blocks
#+begin_example
specie    = ion
          | neutral
          | leak    -- or non_specific

-- charged particles
ion     = (name, charge, concentration_int, concentration_ext)
-- neutral molecules
neutral = (name,         concentration_int, concentration_ext)
-- non specific current, summarising all leak effects
leak    = ()

-- state of the simulator provided read-only to the mechanisms
globals = (dt, voltage, temperature, ...)

 -- user defined, per mechanism
parameters = (...)
state      = (...)
#+end_example

Also, we note that it is better to return a /rate of change/ instead of a new
value and leave integrating that into the new state to the engine. In the
voltage update, we’re integrating schematically
\begin{align}
\frac{d}{dt}v = - \mathcal{L}[v] + \sum_{mech} I_{mech}
\end{align}
Here, currents can have a voltage dependency, so it can be linearized as
\begin{align}
\frac{d}{dt}v &= - \mathcal{L}[v] + \sum_{mech} (g_{mech}(v) v + c_{mech}) + \mathcal{O}(v^2)\\
c_{mech} &= const\\
g_{mech} &= \frac{dI_{mech}}{dU}
\end{align}
For stability, we solve this via implicit Euler, so we need to use $v(t + \Delta
t)$ in the rhs. Ignoring the effect of higher order terms (rightly or wrongly)
we need to know the values $g_{mech}(v)$ rather than just $I_{mech}(v)$. Thus,
the /rate of change/ is given by the pair $(I, g)_{mech}$.

Similar, to modify concentrations $C$, collect $d C/dt|_{mech}$ terms from
mechanisms, sum them up, and apply backwards Euler. We would also need to get
the partial derivative of these terms with respect to $C$ for stability. Thus,
we write ~state'~ and ~species'~ symbolically for these rates.
#+begin_example
M: parameters -> ((globals, species, state) -> state',
                  (globals, species, state) -> species')

state  = (x, y)
state' = (d/dt x, d/dt y)

species  = ion
species' = ((I, g=dU/dI),
            (\phi_int = d/dt C_int, d \phi_int/d C_int),
            (\phi_ext = d/dt C_ext, d \phi_ext/d C_ext))
#+end_example

The engine will then combine state and species updates and integrate over them to
obtain new the new simulation state.

Next, the update functions can be decomposed into smaller building blocks
#+begin_example
-- density mechanism
state_update: (globals, species, state) -> state'
state_update = ode_system
             | reaction

-- point mechanism
state_update = state_machine
#+end_example

* Composition
We define composition rules for mechanisms as follows
1. state
   1. disjoint mechanisms are updated in arbitrary order
   2. multiple updates to the same state variable are combined by addition of
      the resulting rates ~state'~
2. species
   1. all rates are computed in arbitrary order
   2. the resulting list is reduced into a single rate per state variable, again
      without a known order
   3. the result is applied to the current state

* Reaction Systems
** Syntax
- reactions are usually written as
  \begin{align}
  c_A A + \dots \rightarrow c_X X + \dots
  \end{align}
  in chemistry
- or equivalently
  \begin{align}
  0 = c_X X + \dots - c_A A - \dots
  \end{align}
- the reactants $A$ are considered mass fractions
  - implicitly $A + \dots + X + \dots = 1$ due to conservation of mass
  - Do we need something else?
- We approximate this by ASCII notation
   #+begin_example
   cA*A + ... -> cX*X + ...
   #+end_example
  - the symbols ~->~, ~<-~, and ~<>~ are allowed, where the latter implies a
    bi-directional reaction
    #+begin_example
    cA*A + ... <> cX*X + ...
    #+end_example
    is the same as
    #+begin_example
    cA*A + ... -> cX*X + ...
    cX*X + ... -> cA*A + ...
    #+end_example