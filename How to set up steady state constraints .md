Often, the dynamics of the model should be in a steady state at the beginning of a simulation. This reflects the biological situation of cells being in a quite, resting state.

A steady state constraint can be use by assigning:

```
#!matlab
ar.model(jm).condition(jc).qSteadyState(:) = 1;
```
for each model ```jm```