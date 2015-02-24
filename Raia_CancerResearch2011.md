# IL-13 induced JAK2/STAT5 signaling model in MedB-1 cells

**Reference:** Raia et al. [Dynamic Mathematical Modeling of IL13-induced Signaling in Hodgkin and Primary Mediastinal B-cell Lymphoma Allows Prediction of Therapeutic Targets.](http://cancerres.aacrjournals.org/content/71/3/693) Cancer Research 71, pp. 693-704, 2011. 

**Folder:** `/Examples/Raia_CancerResearch2011`. 

**Facts:** The model contains 205 data points, 39 free parameters and 4 experimental conditions.


## Summary ##
This page provides a guided tour through the D2D software using the dynamical model of JAK2-STAT5 signal transduction published in [Raia et al., Cancer Research 2010](http://cancerres.aacrjournals.org/content/71/3/693). All required definition files are located in `/Examples/Raia_CancerResearch2011`, and their respective subfolders.

## Model definition ##
The file `il13_jak2_stat5.def` in the `/models` subfolder specifies the ODE model, e.g. names and units of the dynamic variables and their interplay by providing reaction schemes. A model definition file is divided in several sections that are described in detail on [Setting up models](https://bitbucket.org/d2d-development/d2d-software/wiki/Setting%20up%20models). Most prominently the differential equation system is defined in the REACTIONS part as conversion scheme.
```
#!matlab
...
REACTIONS
Rec             ->  IL13_Rec        CUSTOM "il13_level * Kon_IL13Rec * 2.265 * Rec"
Rec             ->  Rec_i           CUSTOM "Rec_intern * Rec"
Rec_i           ->  Rec             CUSTOM "Rec_recycle * Rec_i"
...
```
Here, the membrane associated receptor either forms a complex with the ligand IL13 (first line) or is internalized (second line). The internalized receptor is again recruited to the membrane (third line). Each reaction rate is relative to the involved dynamic variables. The D2D software parses the reaction rate specification and considers each term that is not a dynamic variable as parameter, which later can be estimated from the data. As `il13_level` is set to the input dose for each experiment the generated parameters are `Kon_IL13Rec`, `Rec_intern` and `Rec_recycle`.

## Data definition ##
The file `MedB1_real_data.def` in the `/data` subfolder specifies the observation function, i.e. the connection between dynamic variables and experimental data. Similarly to above a data definition file is divided in several sections that are also explained in detail on [Setting up models](https://bitbucket.org/d2d-development/d2d-software/wiki/Setting%20up%20models). The observation function is defined in the OBSERVABLES part and the associated error model after the keyword ERRORS.
```
#!matlab
...
OBSERVABLES
RecSurf_obs		C   au  conc.   0   0   "Rec + IL13_Rec + p_IL13_Rec"
IL13_cell_obs		C   au  conc.   0   0   "scale_IL13_cell_obs * IL13_cell"
...
ERRORS
RecSurf_obs		"RecSurf_obs1 + RecSurf_obs2*RecSurf_obs"
IL13_cell_obs	"IL13_cell_obs1 + IL13_cell_obs2*IL13_cell_obs"
...
```
In these exemplary lines the total amount of receptor on the surface is defined as the observable `RecSurf_obs`. As the IL13 concentration can only be observed on a relative scale, the observational parameter `scale_IL13_cell_obs` is introduced. For each observable it is required to specify an error model, in this case a relative error `RecSurf_obs2*RecSurf_obs` with an offset `RecSurf_obs1` is implemented.

## Data file ##
`MedB1_real_data.xls`

## Setup ##
`Setup.m`
Global variable `ar`

## Plotting and Fitting ##
`arPlot`, `arPlotter`, `arFit`, `arFitLHS`, Export figures

![Alt text](figures/raia_cancerresearch2011.png "Raia et al., Cancer Research 2010")

## Profile Likelihood ##
`ple`, `plePlot`, `arPLETrajectories`, Export figures