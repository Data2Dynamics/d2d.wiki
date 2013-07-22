Often, the dynamics of the model should be in a steady state at the beginning of a simulation. This reflects the biological situation of cells being in a quite or resting state.

A steady state constraint can be use by assigning:

```
#!matlab
ar.model(jm).condition(jc).qSteadyState(:) = 1;
```
for each model with index ```jm``` and experimental condition with index ```jc```. The violation of the constraints are then displayed in the output of the ```arChi2``` function, and are used in the optimization of the model.

The constraints are implemented as *soft* constraints. The *strength* of the constraint to be fulfilled is controlled by the field:
```
#!matlab
ar.model(jm).condition(jc).stdSteadyState
```
It indicates the deviation from zero of the first derivative of the dynamics with respect to time dx/dt at the beginning of the simulation of the respective experimental condition. The smaller ```stdSteadyState``` the *stronger* the constraint.




