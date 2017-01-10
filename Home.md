Welcome to the FitTool wiki!


work in progress. Here will be added all the information to run the fit tool as the code develops.

###The tool consists in one single script (python/myFitter.py), which can perform:
- background (data), signal, background (MC) fits
- write the datacard
- run combine command for the right datacard
- run asimov test for an expected signal of 1 pb
- run bias test with 4 different functions

###The script needs two files containing:


1. The tree from which take the right branch and do an unbinned fit (for data) - first file
2. A histogram for the signal invariant mass distribution reweighted for a cross section of 1 pb - second file
3. A histogram for the MC background invariant distribution already weighted for each bkg dataset and the right lumi - second file

###These are the possible options to be used when launching the script:
* '--binned': if the fit for data will be binned. The default is False, this option will take the TH1 and associate a RooDataHist
* '-H': in case of a binned fit, this is the histogram name
* '-i': this is the input file name for **data**
* '--mh': resonance mass of the study. Needed for combine options
* '--is': name of the file containing the **signal** and **mc** histograms
* '-o': name of the output directory. No need to create it before launching the script
* '--runCombine': to run the combine command and extract the limit
* '--asimov': to run the limits on the asimov dataset (combine -t -1)
* '--blind': don't look at the observed limit (combine --run expected)
* '--doLimitScan': do a _manual_ limit scan, setting by hand the value for r
* '--lowL': low limit of r for limit scan
* '--highL': high limit of r for limit scan
* '--nSteps': steps for the _manual_ limit scan. Number of divisions of (highL-lowL)
* '--nToys': number of thrown toys for the bias study
* '--doBias': to do a bias study (the default is False)
* '--nExpected': set signal ratio for bias study
* '--treeName': tree anem for the unbinned fit
* '--setConstant': set the background (data) fit variables to setConstant(True). The default is False; in this case, in the datacard, the parameters of the bkg fit are set in the nuisance list as _flatParam_
* '--mcHisto': mc histogram name
* '--sigHisto': signal histogram name
* '--rVarName': tree branch/leaf name of the invariant mass (the realVar used in the fit)
  parser.add_option('--rangeVarHigh', dest="rangeVarHigh", type="float", default="4000.",
  parser.add_option('--rangeVarLow', dest="rangeVarLow", type="float", default="600.",
  parser.add_option('--nDivisions', dest="nDivisions", type="int", default="40",
##Examples to run the script  
###Perform the fit
* python python/myFitter.py -i data_file.root --mh 740 --is signal_and_mc_histos_file.root

###Run Combine
* python python/myFitter.py -i data_file.root --mh 740 --is signal_and_mc_histos_file.root --runCombine

###Run bias test
* python python/myFitter.py -i data_file.root --mh 740 --is signal_and_mc_histos_file.root --doBias --nToys 10000 --nExpected 1
