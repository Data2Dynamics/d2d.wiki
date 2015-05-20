The default parameter estimation procedure of the d2d-framework uses a deterministic optimisation algorithm (LSQNONLIN) based on evaluated sensitivities, which are integrated together with the ODE system.
This approach is justify in [ [1] ](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0074335) to be the most efficient and reliable for typical problems in Systems Biology.
The initial parameters in a multi-start setup are taken from a Latin hypercube sampling.

However, plenty of other optimisation algorithms which are described in [ [1] ](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0074335) can be utilised, too.
These comprise stochastic methods, e.g. different realisations of particle swarm optimisation, evolutionary strategies and hill climbing strategies.
They are accessible via
```
#!matlab
arFitEvA2(optimizer_index)
```
with the index ranging from one to thirteen for the different methods described in [EvA2 Optimization Framework](http://www.ra.cs.uni-tuebingen.de/publikationen/2010/Kron10EvA2Short.pdf).

In addition, several deterministic optimisation procedures and functions, e.g. the MATLAB function fmincon or a self-written algorithm containing SR1 updates of the Hessian can be used and controlled via
```
#!matlab
ar.config.optimizer = 1:7;
ar.config.optim.***
```
where the latter struct contains various optimisation parameters.

[1] Raue A., et al. Lessons Learned from Quantitative Dynamical Modeling in Systems Biology. PLOS ONE, 8(9), e74335, 2013.