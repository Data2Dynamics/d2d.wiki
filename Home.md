# Data 2 Dynamics Software

Contact: Andreas Raue - <andreas.raue@fdm.uni-freiburg.de>

**The software can be downloaded from the box on the right hand side of the [overview](overview) webpage.**

The Data 2 Dynamics software package is a collection of numerical methods for quantitative dynamic modeling and a comprehensive model and data description language. The software facilitates the construction of dynamical models for biochemical reaction networks. The key feature is reliable and efficient model calibration and parameter estimation using numerical optimization methods and the assessment of measurement and model prediction uncertainties. To this end various approaches are provided.

* Measurement noise of experimental data can either be explicitly provided or simultaneously estimated with the model dynamics. For the latter approach a parameterized noise model is used.
* Model inputs can be implemented as parameterized functions or splines and can be estimated together with the model dynamics.
* For model calibration, i.e. parameter estimation, both stochastic and deterministic numerical optimization algorithms can be used.
* For uncertainty analysis of model parameter and predictions, the profile likelihood approach and Markov chain Monte Carlo sampling approaches are available.
* For efficient numerical solution of the dynamics and derivate calculations parallelized numerical solvers are implemented.
* The software is open source and free for non-commercial usage.

** Please cite this software by:** Raue A., et al. [Lessons Learned from Quantitative Dynamical Modeling in Systems Biology.](https://bytebucket.org/d2d-development/d2d-software/wiki/documents/QDM_PLoS_ONE_preprint.pdf) PLoS ONE, in press, 2013.

The software and the theoretical concepts implemented therein were developed based on Systems Biology applications, some of them are provided as [example applications](Example applications). Further information about [theoretical concepts](Theoretical concepts) and references are provided as well.

##[1. Installation and system requirements](Installation)##

##[2. Setting up models](Setting up models)##

##[3. First steps](First steps)##

##[4. Example applications](Example applications)##

##[5. Theoretical concepts](Theoretical concepts)##

##Frequently asked questions##
* [How to set up steady state constraints ?](How to set up steady state constraints) 
* [How to implement a bolus injection ?](How to implement a bolus injection) 
* [How to implement a moment ODE models ?](How to implement a moment ODE models) 

## Copyright notice ##
Copyright © 2013 D2D development team. All rights reserved. [Copyright text and third party software license information.](Copyright and third party license information)