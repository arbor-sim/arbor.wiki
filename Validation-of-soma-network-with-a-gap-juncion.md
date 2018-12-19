# Model
A network of 2 identical somas with **nax**, **kamt** and **kdrmt** mechanisms in 3 configurations:
1. Unconnected 
2. Connected by a single gap junction
3. Connected by a single gap junction and with tweaked nax parameter on one of the somas

Built in Arbor, and Neuron and solved numerically using Julia. 

# Voltage and Current equations 
The set of differential equations governing the current and voltage of the somas are: 
```
dV/dt = I(m0, h0, m1, h1, m2, V)    (1)
dm0/dt = (m0inf(V)-m0)/m0tau(V)     (2)
dh0/dt = (h0inf(V)-h0)/h0tau(V)     (3)
dm1/dt = (m1inf(V)-m1)/m1tau(V)     (4)
dh1/dt = (h1inf(V)-h1)/h1tau(V)     (5)
dm2/dt = (m2inf(V)-m2)/m2tau(V)     (6)
```
where m0, h0 control the current changes of nax; m1, h1 control kamt; m2 controls kdrmt.

The Neuron and Julia solutions use the cvode solver from the Sundials package to solve the ODE system.\
The Arbor solution decouples equation (1) from the rest, making the assumption that the m and h variables are not a function of voltage, to solve equations (2)-(6) exactly. This is a reasonable assumption for small enough time steps.


# Gap Junctions
Gap Junctions are modeled as a conductance between 2 compartments (somas).

Arbor handles gap junctions using one of 2 methods: 
1. Using an implicit method: the voltage of the 2 connected somas is calculated simultaneously in the same procedure at every time step. This means that the contribution of the gap junctions is part of equation (1).
2. Using an explicit method: The current and voltage of the 2 somas are solved separately at every time step; the current of the gap-junction is calculated from the potential difference of the two somas and that current is used as a contribution to the soma currents for the next iteration.

Neuron handles gap junctions using one of 2 methods:
1. Using an explicit method: Similar to Arbor's explicit method.
2. Adding the linear equation of the gap-junction to the tree matrix current balance equations; i.e. adding a new differential equation to the system of ODEs solved by cvode. 

We have tested all 4 methods in Arbor and Neuron. 
For Arbor, explicit and implicit methods give very similar results. The results displayed in this document are the results of the implicit method, but the explicit method could have been used with minor changes.   
For Neuron, the results of using the cvode method match the Julia solution more closely than the explicit method. We use the cvode results in this document. 

# Results 
We present the graphs of the 3 models in Arbor, Neuron and Julia. 

## Unconnected somas:
Two identical somas, with nax, kamt, and kdrmt mechanisms; subjected to a continuous current stimulus that is delayed for 10ms for one of the two somas.

![](https://lh5.googleusercontent.com/m3YGY2o1D2eBT-F89QbR8RfdL2658wlHYpoh1BZ5SAvJYsF4BfppRJo20c1Rob7FksW12RScMNs7wA5SqSbhT_9pXg3bu8fVf5-aH_-ujZl6_Aty-NM68aQwow70LtOfU2bZf9C6)

    Zoomed in:

![](https://lh5.googleusercontent.com/254Ls9atj-X9lZT_IPbP645slOTzsryCjNYp2i3PbOpUkoxVoSouLKF6DvSyKCleaxfEeD7lVt5AVnKHIuyO-Ba1kJH6qMMp6gZ7u653L7N9P9z-Uw3ILYi-43Xnx--wnVlM92qf)

## Gap Junction connected somas:
Two identical somas, with nax, kamt, and kdrmt mechanisms; subjected to a continuous current stimulus that is delayed for 10ms for one of the two somas.

![](https://lh3.googleusercontent.com/cLtwgCEm-YiKfVQMLg2gy3fuBl_WhkpGX3uCueAj8YLKSvO55JxYFGWK3ZmIyqhMDYPHk3X_1XvrTxlnHCVHNlrnhkIlBrc8kLhDX_TH2csxcyJ4OUKQZ2fPD4L0JO6b9a-H7wOg)

    Zoomed in:

![](https://lh3.googleusercontent.com/D3ChWYloo12sj3k5hk4vRC6TNWE20JnulFlFbZ0UAMKFlU0y_zrCsqY46M6YIIkh0drs_4C67L4t2iAnzbgA_fPak264DGs53AYeniTr)

## Gap Junction connected somas - different soma parameters:
Two somas, with nax, kamt, and kdrmt mechanisms - with different nax properties; subjected to a continuous current stimulus that is delayed for 10ms for one of the two somas.

![](https://lh5.googleusercontent.com/YAsdwprncRcjqNXqbJvhr3H89oASLhixtbj_Y91TX48K6OmuXVR-PosKK72xnfunWagk5hAOcQekoYa769Cwzvw55I_J6kyhVzND3UHjsH4dwUNGjcEK5fH2R3wEfWMvMGRVcAe7)

    Zoomed in:

![](https://lh3.googleusercontent.com/AnKQxEqcLaPRH7j2q7yvGCfz2maXER3qrxxHSM2BvtTPBYun71FdCcBWrKmsFdIfXEsy7T-LhCPgFRI6Z5za3jhaEnNkiwNsiJn7osgaU01SYIWHFEyRHE13rjfieOSIWooRP4kU)
