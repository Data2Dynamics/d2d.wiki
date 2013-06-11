##Defining the INPUT: step functions and user defined functions
In the INPUT section of the model (or data) definition file one can use, instead of *pure* mathematical expression like k1*exp(-k2*t) also step functions. There are two options for step function:

* "step1(t, level1, switch_time, level2)"
* "step2(t, level1, switch_time1, level2, switch_time2, level3)"