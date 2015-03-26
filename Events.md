In some cases, experiments contain sudden events; such as a addition of an inhibitor or a washing step. Depending on how the system is modelled, such events can induce sudden (near) discontinuities in the model simulations. Considering the ODE solver uses automatic step size control, this can be problematic as the simulation may skip over aforementioned events. Rather than limiting the manually step size, it is better to specify such events. This signals the solver to only integrate up to the point of the event and then re-initialize the integrator to perform the remainder of the simulation.

There are two ways to make use of the event system.

### Automated ###
To automatically scan the model inputs for events (such as step functions), invoke the command

```
#!matlab
arFindInputs
```
This command stores the event locations in an internal list.