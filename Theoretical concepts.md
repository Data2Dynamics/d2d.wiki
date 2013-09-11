**Topics**

[TOC]

## Main functionality ## 

The main features of the software, **comprehensive estimation of measurement noise and model dynamics**, **efficient simulation of dynamics and derivatives** and **reliable parameter estimation** was presented and analyzed in 

* Raue A., et al. [Lessons Learned from Quantitative Dynamical Modeling in Systems Biology.](https://bytebucket.org/d2d-development/d2d-software/wiki/documents/QDM_PLoS_ONE_preprint.pdf) PLoS ONE, in press, 2013.

## Performance benchmarks ##

The software was awarded twice as **best performer** in the [Dialogue for Reverse Engineering Assessments and Methods (DREAM)](http://www.the-dream-project.org/). 2011 in the [DREAM6 Estimation of Model Parameters Challenge](http://www.the-dream-project.org/challenges/dream6-estimation-model-parameters-challenge) and 2012 in the [DREAM8 Network Topology and Parameter Inference Challenge](http://www.the-dream-project.org/challenges/network-topology-and-parameter-inference-challenge).

* Steiert B., et al. [Experimental Design for Parameter Estimation of Gene Regulatory Networks](http://www.plosone.org/article/info:doi/10.1371/journal.pone.0040052). PLoS ONE 7(7), e40052, 2012.

## Input estimation ##

Model input often have to be estimated from experimental data as well. For a statistically sound description of the model the input signals should be comprehensively estimated with the model dynamics.

* Schelker M., et al. [Comprehensive estimation of input signals and dynamical parameters in biochemical reaction networks](http://bioinformatics.oxfordjournals.org/content/28/18/i529.abstract). Bioinformatics 28(18), i522-i528, 2012.

## Uncertainty analysis and experimental design ##

The software implements the profile likelihood approach

* Raue A., et al. [Structural and practical identifiability analysis of partially observed dynamical models by exploiting the profile likelihood.](http://bioinformatics.oxfordjournals.org/cgi/content/abstract/btp358v1) Bioinformatics 25(15), 1923-1929, 2009.

This general approach allows to infer both the structural and the practical [identifiability of parameters](http://en.wikipedia.org/wiki/Identifiability) in non-linear and possibly dynamic models by calculating the [profile likelihood](http://en.wikipedia.org/wiki/Likelihood_function#Profile_likelihood). Furthermore, it can be used to calculate likelihood-based [confidence intervals](http://en.wikipedia.org/wiki/Confidence_interval) and to [design optimal experiments](http://en.wikipedia.org/wiki/Optimal_design) that improve parameter identification and therefore also the predictability of a model.

![Alt text](figures/ple.png "Profile likelihood approach.")

An application to a model from cell biology (Becker et al., Science 2010, see in [example applications](Example applications)) that illustrates the iterative cycle between modeling and experimentation can be found in:

* Raue A., et al. [Identifiability and Observability Analysis for Experimental Design in Non-Linear Dynamical Models.](http://link.aip.org/link/?CHA/20/045105) Chaos 20(4), 045105, 2010.

A more general overview about identifiability and its consequences on model predictions in terms of [observability](http://en.wikipedia.org/wiki/Observability) can be found in:

* Raue A., et al. [Addressing Parameter Identifiability by Model-Based Experimentation.](http://dx.doi.org/10.1049/iet-syb.2010.0061) IET Systems Biology 5(2), 120-130, 2011.

The results obtained by the profile likelihood approach were compared to results of [Markov-chain Monte Carlo sampling](http://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo) in:

* Raue A., et al. [Joining Forces of Bayesian and Frequentist Methodology: A Study for Inference in the Presence of Non-Identifiability.](http://dx.doi.org/10.1098/rsta.2011.0544) Phil. Trans. Roy. Soc. A 371, 20110544, 2013.
* Hug S., et al. [High-Dimensional Bayesian Parameter Estimation: Case Study for a Model of JAK2/STAT5 Signaling.](http://dx.doi.org/10.1016/j.mbs.2013.04.002) Mathematical Biosciences, in press, 2013.

The profile likelihood approach was extended to cover arbitrary model predictions in:

* Kreutz C., et al. [Likelihood based observability analysis and confidence intervals for predictions of dynamic models.](http://www.biomedcentral.com/1752-0509/6/120/abstract) BMC Systems Biology 6, 120, 2012.

A general overview about the profile likelihood methodology is given in:

* Kreutz C., et al. [Profile Likelihood in Systems Biology.](http://onlinelibrary.wiley.com/doi/10.1111/febs.12276/full) FEBS Journal 280(11), 2564-2571, 2013.

See also [Profile Likelihood Approach](http://www.fdmold.uni-freiburg.de/~araue/pmwiki.php/Projects/ProfileLikelihoodApproach) for questions concerning the profile likelihood approach.