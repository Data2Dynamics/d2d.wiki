# Distrubuted Computing

In addition to [multi-threading](Parallelization), some functions take advantage of PARFOR loops that are provided by the MATLAB distributed computing toolbox. The MATLAB distributed computing toolbox can either be used to open a pool of MATLAB workers on a local machine (with multiple cores) or on a cluster over the network. For instance MATLAB pool with 4 workers can be opened locally by `matlabpool local 4`. Contact your MATLAB cluster administrator for further information. For some functions, e.g. that read or write files on the hard disk, a local pool of workers is more usedfull or even required. See the discription of parallel function in the following:

* `arParseModel.m` uses a PARFOR loop to accelerate the symbolic calculations for the different experimental conditions and data sets. 

* `arWriteCFiles.m` uses a PARFOR loop to accelerate the writing of c-code to the hard disk for the different experimental conditions and data sets. For this function is might be required to open a local pool of workers, that share access to the harddisk. 

* `arCompile.m` uses a PARFOR loop to accelerate the compiling of the c-code for the different experimental conditions and data sets to genereate the mex-file. 

Before the following functions can be used on a cluster, the function `arCompileCluster.m` has to be called to generate corresponding mex-files on each cluster worker.

* `arChi2s.m` or `arChi2LHS.m` uses a PARFOR loop to accelerate the objective function evaluation for the different parameters sets. Before this function can also be used on a cluster the function `arCompileCluster.m` has to be called to generate corresponding mex-files on each cluster worker.

### Performance Comparison

We use the example application  [Epo induced JAK2/STAT5 signaling model in CFU-E cells](Bachmann_MSB2011) to illustrate speed up on a quad-core computer using `matlabpool local 4`:

* arParseModel: 115.35 sec vs. 81.87 sec
* arWriteCFiles: 281.16 sec vs. 166.17 sec
* arCompile: 36.18 sec vs. 20.16 sec