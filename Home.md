Welcome to the FitTool wiki!


work in progress. Here will be added all the information to run the fit tool as the code develops.

The tool consists in one single script (python/myFitter.py), which can perform:
- background (data), signal, background (MC) fits
- write the datacard
- run combine command for the right datacard
- run asimov test for an expected signal of 1 pb
- run bias test with 4 different functions

The script needs a file containing: 

 
1. The tree from which take the right branch and do an unbinned fit (for data)
2. A histogram for the signal invariant mass distribution reweighted for a cross section of 1 pb
3. A histogram for the MC background invariant distribution already weighted for each bkg dataset and the right lumi

These are the possible options to be used when launching the script.