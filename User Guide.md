# Model Definition File #

A model definition file is a plain text file with the ending .def located in the subfolder /Models of the current MATLAB working directory, see example applications in the /examples subfolder of the main code folder. The model definition files are structured in various section:
```
#!matlab

DESCRIPTION
PREDICTOR
COMPARTMENTS
STATES
INPUTS
REACTIONS (or ODES)
INVARIANTS
CONDITIONS
```
Each section will be explained in the following.

##DESCRIPTION section

Can be used to store meta information about the model as quoted line of text, e.g.
```
#!matlab

DESCRIPTION
"Model of Epo receptor internalization"
"Assembled by RG Timmer & RG Klingmüller"
"Date: 2010"
"Version: 1.0"
```

##Defining the INPUTS

###Step functions and user defined functions
In the INPUT section of the model (or data) definition file one can use, instead of *pure* mathematical expression like k1*exp(-k2*t) also step functions. There are two options for step function:

* "step1(t, level1, switch_time, level2)"
* "step2(t, level1, switch_time1, level2, switch_time2, level3)"