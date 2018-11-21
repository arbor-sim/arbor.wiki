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
Arbor handles gap junctions using an implicit method: the voltage of the 2 connected somas is calculated simultaneously in the same procedure. This means that the contribution of the gap junctions is part of equation (1). 
Neuron handles gap junctions by adding the linear equation of the gap-junction to the tree matrix current balance equations; i.e. it adds a new differential equation to the system of ODEs solved by cvode. 
