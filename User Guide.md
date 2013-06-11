[TOC]

# Model Definition File #

A model definition file is a plain text file with the ending .def located in the subfolder /Models of the current MATLAB working directory, see example applications in the /examples subfolder of the main code folder. The model definition files are structured in various section:
```
#!matlab

DESCRIPTION
...

PREDICTOR
...

COMPARTMENTS
...

STATES
...

INPUTS
...

REACTIONS (or ODES)
...

INVARIANTS
...

CONDITIONS
...
```
Each section will be explained in the following. Lines in the model definition file can be commented out using "//".

##DESCRIPTION section

Can be used to store meta information about the model as quoted lines of text, e.g.
```
#!matlab

DESCRIPTION
"Model of Epo receptor internalization"
"Assembled by RG Timmer & RG Klingmüller"
"Date: 2010"
"Version: 1.0"
```

##PREDICTOR section
Is used to define the independent variable / the predictor. For dynamics model, this is usually time, e.g.
```
#!matlab

PREDICTOR
t               T   min     time	0	100
```
* The 1st argument specifies the unique identifier (here "t") that can be used in the mathematical expressions later. 
* The 2nd-4th argument specify the unit type (here "T" = time), the unit itself (here "min"), and a label used for plots (here "time"). 
* The 5th and 6th argument specify the range of the independent variable (here 0-100 minutes).

## Defining COMPARTMENTS
Can be used to define compartments in a model, for instance cytosol and nuclear compartment in the cell
```
#!matlab

COMPARTMENTS
cyt             V   pl      vol.        0.4
nuc             V   pl      vol.        0.275
```
The concentration dynamics of the model, in particular the transport reactions, are solved with respect to the size of the compartments.

* The 1st argument specifies the unique identifiers (here "cyt" and "nuc") that can be used in the mathematical expressions later. 
* The 2nd-4th argument specify the unit types (here "V" = volume), the units itself (here "pl"), and labels used for plots (here "vol."). 
* The 5th argument specify the numerical size of the compartments

If no compartments are required, the section should be left empty.

##Defining the dynamic STATES of the model
This section describes the model quantities that evolve dynamically as specified by the reactions / ODE system defined later.
```
#!matlab

STATES
STAT5           C   nM      conc.       cyt 1
pSTAT5          C   nM      conc.       cyt 1
npSTAT5         C   nM      conc.       nuc 1
```
* The 1st argument specifies the unique identifiers (here "STAT5", "pSTAT5" and "npSTAT5") that can be used in the mathematical expressions (reactions / ODE system) later. 
* The 2nd-4th argument specify the unit types (here "C" = concentration), the unit itself (here "nM"), and a plain text used for plots (here "conc."). 
* The 5th argument specify the compartment where the state lives in (here either "cyt" or "nuc"). This can be left empty if no compartments were specified above.
* The 6th argument is a flag if the state should be showed in plots (0=no, 1=yes).


##Defining the INPUTS

###Step functions and user defined functions
In the INPUT section of the model (or data) definition file one can use, instead of *pure* mathematical expression like k1*exp(-k2*t) also step functions. There are two options for step function:

* "step1(t, level1, switch_time, level2)"
* "step2(t, level1, switch_time1, level2, switch_time2, level3)"