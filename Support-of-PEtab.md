# About PEtab

The SBML model definition is an established standard in the systems biology community for communicating information about models. A full description of the parameter estimation problem is not covered by SBML.

To make parameter optimization problems interchangeable between different toolboxes and programming languages, the  format **PEtab** (Parameter Estimation Tabulars) was agreed upon. In general, the format consists of (exactly) one SBML-file describing the model, that is accompanied by several tab separated files (*.tsv), that describe the observation functions, the measurement values, condition specific settings, and the parameter settings for optimization. The standards of this data format are specified in full detail on [this webpage](https://petab.readthedocs.io/en/latest/).

## Import PEtab

There is two different ways to utilize the import functionality of d2d:

### 1. Fully automated

The function `arImportPETab` by default gets specified following the naming conventions. For the given (or automatically detected) files, this function does the following in a automated manner:

* Read in the model.sbml file via `arParseSBML` and write a model.def file
* Call `arLoadModel('model.def')`
* Construct adequate `data` structs that are appended to the `ar.model`-struct via `arCreateDataStruct` and `arAddDataStruct`
* Account for condition specific changes via `arLoadCondPEtab`
* Call `arCompileAll` to compile model and data
* Call `arLoadParsPEtab` to load correct parameter values, bounds, etc..
* perform preEquilibration (via `arSteadyState`) if specified

### 2. Manually importing PEtab

Of course, you can do the above steps also in an adequate script yourself. This might be required when your model has specific features that are (not yet) covered by `arImportPEtab`. A good understanding of d2d and the respective functions is therefore necessary.

## Tests

In the folder `Examples/ToyModels/PEtab_Tests` some small test scenarios describing parameter optimization problems are defined. The script `TestFeature.m` will perform the tests and checks for agreement with provided values of likelihood and chi2 as well as some simulation results. The [test suite](https://github.com/PEtab-dev/petab_test_suite) was proposed in the publication to resemble a sequence of minimal examples to check the support of the PETab format.

## Export PEtab

_Warning! Exporting functionality is currently in beta state._

For standard modeling projects, the goal is to automatically export your d2d modeling project into PEtab using `arExportPEtab`. This allows for compatibility with other modeling frameworks in a straightforward manner. 