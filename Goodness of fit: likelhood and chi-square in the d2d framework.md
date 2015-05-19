At this page, the following aspects and their relationship are explained:

* objective function for parameter estimation 
* output of arChi2 
* vertical axis of the profile likelihood plots
* impact of priors 
* impact of the number of parameters
* impact of fitting error parameters
* impact of the bessel correction

## arChi2 ##
arChi2 is THE function for assessing the mismatch between model and data. 

By default, arChi2 calles arSimu and therefore integrates the ODE and updates the model predictions based on the current parameters in ar.p.

Then the following variables assessing goodness of fit are calculated:

* ar.chi2 is the sum of ar.model(m).data(d).chi2 for all data poins (all m and d) which are used for fitting
* ar.chi2err is the sum of all ar.model(m).data(d).chi2err from all parameter dependent measurment errors used for fitting 
* ar.chi2prior is the penalty originating from priors for the parameters. For Gaussian priors, the penalties have to following form: "(ar.mean(jp)-ar.p(jp))./ar.std(jp)".
* ar.chi2constr is a penalty originating if steady state constraints are introduced for dx/dt at the first time point. Qualitatively, such constraints are "(dxdt ./ x) ./ ar.model(m).condition(c).stdSteadyState".
* ar.chi2fit = 0;


The output written at the command line is -2*log(L) = 2*ar.ndata*log(sqrt(2*pi)) + ar.chi2fit
and looks the following:

>> arChi2
-2*log(L) = -130.824, 46 data points, 16 free parameters, first order optimality criterion 0.340897 (0)

Negative values for -2*log(L) only occurs if error parameters are fitted, i.e. if ar.config.fiterrors equals to one. The standard chi-square is obtained by 

>> ar.config.fiterrors=0;

>> arChi2

global chi^2 = 33.0002, 46 data points, 16 free parameters, first order optimality criterion 0.244546 (0)

However, note that the estimated parameters in general depend on the fitted errors. 
Therefore, if ar.config.fiterrors is altered, the minimum changes.

 