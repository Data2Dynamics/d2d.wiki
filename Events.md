In some cases, experiments contain sudden events; such as a addition of an inhibitor or a washing step. Depending on how the system is modelled, such events can induce sudden (near) discontinuities in the model simulations. Considering the ODE solver uses automatic step size control, this can be problematic as the simulation may skip over aforementioned events. Rather than limiting the manually step size, it is better to specify such events. This signals the solver to only integrate up to the point of the event and then re-initialize the integrator to perform the remainder of the simulation.

There are two ways to make use of the event system.

### Automated ###
To automatically scan the model inputs for events (such as step functions), invoke the command

```
#!matlab
arFindInputs
```
This command stores the event locations in an internal list. After arFindInputs has completed, invoke

```
#!matlab
arLink
```
to relink the model. Subsequently invoke 
```
#!matlab
ar.config.useEvents = 1
```
to make use of the event system.

### Manually ###
Events are stored in both the condition substructure and data substructure of the ``ar`` structure. Adding events manually is straightforward. To add events to specific datasets, add them to the list in the ``ar`` structure under ``ar.model(#).data(#).tEvents``. Events pertaining to specific conditions can analogously be added to the condition substructure as ``ar.model(#).condition(#).tEvents``. To activate events for a specific condition or dataset, set the variable ``ar.model(#).data/condition(#).qEvents`` to 1. Subsequently invoke ``arLink`` and set ``ar.config.useEvents`` to 1 as in the automated example.