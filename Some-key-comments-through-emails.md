# Organization of HPDF database

## P. Dera
If properties such as chemical composition (e.g. Mg2SiO4 or Mg1.8Fe0.2SiO4) and phase (olivine, wadsleyite, ringwoodite, or alpha, beta, gamma) are specified by separate keywords, then a database of JCPDS/HPDF files (with single entries corresponding to one composition/phase) could be automatically searched for all existing alternative entries corresponding to the same phase and composition.  Currently in JCPDS these (phase and composition) are either identified by file name or in the comment keyword, which is not optimal.

# Multiple sets of the same parameters versus Single set of the parameters in one HPDF

## D. Shim

Even if we have K0, K0’ from one publication, we could have a situation where thermal expansion is from elsewhere.  Then we need to be able to add comments for K0, K0’ and alpha separately, even though we choose to put one set of K0 and K0’.

So I feel that capability of commenting different parameters separately is important.

For the case of putting multiple sets of K0 and K0’ for example, we can make HPDF (new name Przemek suggested) parsers to choose.  But I personally feel this is too much choice.  So I prefer to have one source for each parameter in a HPDF.  