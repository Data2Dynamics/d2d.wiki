# Smad-Complex formation model in Hepa1.6

The model definition files are found in the folder Examples/Lucarelli_TGFb_2017

## Model version 1: “TGFb_ComplexModel_ModelSelection_L1”: Model used for selection of complexes via L1-penalization
* 21 parameters
* TGFb binds and directly activates receptors
* Active receptors phosphorylate Smad2 and Smad3
* Two-step activation with backward reaction: Smad <-> pSmad <-> ppSmad with the same rates for Smad2 and Smad3
* Each complex has its own association rate, only ppSmad2 and ppSmad3 can form a complex
* Dephosphorylation of Smads directly induces dissociation of the complexes
* The dephosphorylation rates depend on the ppSmads (Smad2 or Smad3) and not on the complex in which as ppSmad occurs
* Smad2 and Smad3 can only form complexes after activation
* All 10 possible complexes formed by different trimer-combinations of Smad2, Smad3 and Smad4
* Initial values: only unphosphorylated Smads occur, complexes of unphosphorylated complexes are in the steady state
