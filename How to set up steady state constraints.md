Often, the dynamics of the model should be in a steady state at the beginning of a simulation. This reflects the biological situation of cells being in a quite or resting (i.e. unstimulated) state.

A steady state constraint can be use by assigning typing in the MATLAB command window

```
#!matlab
ar.model(jm).condition(jc).qSteadyState(:) = 1;
```
for each model with index ```jm``` and experimental condition with index ```jc```. It is important to figure out for which experimental condition ```jc``` the steady state constraints should be activated. Here the function ```arShowDataConditionStructure``` can help. It is also important to make sure that the specified condition can really lead to a steady state. 

The violation of the constraints are then displayed in the output of the ```arChi2``` function, and are used in the optimization of the model.

The constraints are implemented as *soft* constraints. The *strength* of the constraint to be fulfilled is controlled by the field:
```
#!matlab
ar.model(jm).condition(jc).stdSteadyState(:) = std_val;
```
It indicates the deviation from zero of the first derivative of the dynamics with respect to time dx/dt at the beginning of the simulation of the respective experimental condition. The smaller ```stdSteadyState```, here given by ```std_val```, the *stronger* the constraint. In principle each constraint component can have an individual ```stdSteadyState``` value, however, this is probably not necessary in most cases.

The remaining question is of course, what a *resonable* value for ```std_val``` is. Here, we can give a hint:
Fulfilling the constraint is an artificially imposed, i.e. not measured, requirement to the model. It is reasonable to weight it equally in the optimization than the entity of experimental data. Also, it is important to consider the typical timescale that is of interest. For instance, the cells might be *allowed* to change over time very slowly. Here is an example script that selects the ```stdSteadyState``` value accordingly:
```
#!matlab
% turn on steady state constraint
ar.model(1).condition(1).qSteadyState(:) = 1; arChi2;

% allow approx. 1e-1 relative deviation from steady state with respect to 200 minutes simulation of dynamics
ar.model(1).condition(1).stdSteadyState(:) = 1e-1 / 200;

% equally weight constraints versus experimental data
ar.model(1).condition(1).stdSteadyState = ar.model(1).condition(1).stdSteadyState * (ar.nconstr/ar.ndata);
```

