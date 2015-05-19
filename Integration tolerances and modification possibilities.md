Integrations within the d2d-framework are performed via the CVODEs package. Therein, a relative and absolute tolerances, RTOL and ATOL, are set. The default values for both are 10^{-6}.
Thus, the integration steps are chosen in a way that the Newton iteration of the implicit backward differentiation formula within CVODEs satisfies the error tolerance given by:
```
RTOL * |x_i| + ATOL
```
, with internal state x_i.

Changing the tolerance values can help improve the speed or convergence by setting lower or higher tolerances, respectively. Hence, there is a trade-off between fast integration, which provide worse chi2 values and sensitivities that can hamper the optimisation.
For the ODE sensitivities, which are integrated simultaneous with the internal states, the relative tolerance is unchanged whereas the absolute tolerance is set to ```ATOL/|p_i|``` for the sensitivity wrt. parameter i.
On the other hand, a high tolerance (e.g. 1.e-12) can lead to very long integration times or even failures in the integration, since the tolerances can't be met with the lowest step size available.

However, the chi2 and sensitivities for the optimisation are computed on the observations given in the model. Thus, a high scaling factor in the observation function can alter the 'real' tolerances of the optimisation.
To adjust the tolerances in order to reach a desired accuracy for the observations, the absolute tolerances can be scaled by ```1/max( sum_i( sum_j( dy_i/dx_j )))``` with observation i and internal state j.

In the d2d-framework, adjustment of ATOL can be set on for the states with 
```
#!matlab
ar.config.atolV = 1;
```
 and for the sensitivities with 
```
#!matlab
ar.config.atolV_sens = 1;
```
, respectively.
The range of the rescaled tolerances are bounded to ```[1.e-4, 1.e-12]``` to preserve a good integration feasibility.