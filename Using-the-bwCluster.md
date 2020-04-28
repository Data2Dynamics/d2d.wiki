# Preface
Already medium scale dynamical models can require large amounts of computational power for fitting and calculation of the profile likelihood. It can take days or even weeks to compute an appropriate number of mult-istart fits on a single high-end PC. The state of Baden-Württemberg provides such resources through the bwHPC concept by granting us access to the [bwForCluster MLS&WISO Production](https://wiki.bwhpc.de/e/Category:BwForCluster_MLS&WISO).

> This article is specific to the high performance computing infrastructure of the state of Baden-Württemberg and the Kreutz & Timmer groups. However, the mentioned functions can probably be adapted to an arbitrary third-party cluster with not too much effort.

# How to get access
The two login nodes
```
bwfor.cluster.uni-mannheim.de
bwforcluster.bwservices.uni-heidelberg.de
```
can be accessed using the RZ (Rechenzentrum) account via `ssh` when the cluster entitlement was granted by the RZ. To gain the entitlement, check the [bwHPC Wiki](https://wiki.bwhpc.de/e/BwForCluster_User_Access) for the point "Become Coworker of an RV". The Kreutz and Timmer group already registered a Rechenvorhaben (RV).

# Some useful commands
* Overview of jobs: `showq`
* Cancel a job: `mjobctl -c [jobId]`
* Cancel all jobs: `mjobctl -c -w user=fr_[yourRzId]`

# D2D cluster functions
The D2D workflow on the cluster in similar to that on the knechte/ruprechte. First, upload (or clone) D2D to the cluster and your D2D workspace, e.g. by using the `scp` command. Then log in to one of the login nodes, load the matlab module by 
```
module load math/matlab/R2019b
```
and type `matlab` to start MATLAB. Now add d2d to the MATLAB path via `addpath`.

## Multi-start fitting
To perform multi-start fitting on the bwFor cluster, use the function `arFitLhsBwCluster`. The usage is similar to calling `arFitLHS` on a local machine. First, load your workspace on the cluster, then run `arFitLhsBwCluster`. You can specify the queue and walltime for the cluster jobs in the arguments of that function. Type `help arFitLhsBwCluster` for further information.

`arFitLhsBwCluster` will create a number of MATLAB instances that perform a small batch of the total number of multistart fitting runs in parallel. Because each of those instances writes its results into a different directory, a results collection function must be run after all jobs have finished:

```
addpath('myD2Dpath')
arLoad('myWorkspace')

% start jobs on standard queue with 1 hour walltime and 10 fits per job
collectfun = arFitLhsBwCluster(1000, 10, 'standard', '01:00:00')

% wait for all jobs to be finished (!) run results collection
collectfun

% results will be stored in 'myWorkspace'
``` 

To achieve optimal performance, choose the number of jobs per node as the number of cores divided by the number of conditions of your model. This can be achieved by adding a local copy of `arClusterConfig` to your workspace in which you can change the value of `conf.n_inNode`. 

## Profile likelihood
Profile likelihood calculation can also be accelerated by using the cluster. The function `pleBwCluster` shares the logic of `arFitLhsBwCluster` and can compute the left and right branch of every profile in parallel. It can this speed up profile likelihood calculation by a factor of up to `2 * [# of fitted parameters]` compared to using `ple`.