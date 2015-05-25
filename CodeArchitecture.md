# Model and Data Setup, Parameter Estimations #

![D2D_CodeArchitecture2.png](https://bitbucket.org/repo/p9RB59/images/2073670121-D2D_CodeArchitecture2.png)

Architecture of the code and the most important commands of the D2D framework. After initialization with ``arInit``, model and data files can be loaded. The latter ones are allowed in various formats. The command ``arCompileAll`` links all model and data files under the various conditions and creates C code. The central ``ar`` struct is created. For further information on the ``ar`` struct, click [here](https://bitbucket.org/d2d-development/d2d-software/wiki/What%20are%20the%20most%20important%20fields%20of%20the%20variable%20ar%3F). Simulation and parameter estimations are performed under MATLAB. Obtained results can be visualised with ``arPlot``. Results can be saved and loaded from a ``workspace.mat`` file and presentations and reports can be created automatically created for documentation. A more detailed overview over important commands can be found [here](https://bitbucket.org/d2d-development/d2d-software/wiki/What%20are%20the%20most%20important%20functions%20in%20d2d%3F).

# Profile Likelihood Estimations #

![D2D_CodeArchitecturePLE.png](https://bitbucket.org/repo/p9RB59/images/1923882882-D2D_CodeArchitecturePLE.png)

An important feature of the D2D framework is the ability of Profile Likelihood Estimations (PLE). An existing ``ar`` struct (see above) can be used to initialise the ``pleGlobals``. Results of ``ple`` can be loaded, saved, plotted and reported separately with respective commands.