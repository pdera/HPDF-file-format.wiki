# What to include in HPDF

### V. Prakapenka

The idea of having new JCPDS format is not only for structural XRD analysis at high P-T, but also having potential for expanding it to include elastic, electronic and optical properties used for Brillouin, Raman, Mossbauer etc spectroscopy, at the same time keeping file format simple and flexible in terms of available data type for particular phase.


# Organization of HPDF database

### P. Dera
If properties such as chemical composition (e.g. Mg2SiO4 or Mg1.8Fe0.2SiO4) and phase (olivine, wadsleyite, ringwoodite, or alpha, beta, gamma) are specified by separate keywords, then a database of JCPDS/HPDF files (with single entries corresponding to one composition/phase) could be automatically searched for all existing alternative entries corresponding to the same phase and composition.  Currently in JCPDS these (phase and composition) are either identified by file name or in the comment keyword, which is not optimal.

# Multiple sets of the same parameters versus Single set of the parameters in one HPDF

### D. Shim

Even if we have K0, K0’ from one publication, we could have a situation where thermal expansion is from elsewhere.  Then we need to be able to add comments for K0, K0’ and alpha separately, even though we choose to put one set of K0 and K0’.

So I feel that capability of commenting different parameters separately is important.

For the case of putting multiple sets of K0 and K0’ for example, we can make HPDF (new name Przemek suggested) parsers to choose.  But I personally feel this is too much choice.  So I prefer to have one source for each parameter in a HPDF.  

# Name of the file format

### K. Dziubek

It is the ICDD who takes care of the JCPDS (Joint Committee on Powder Diffraction Standards) data format, while the HPDF data standard will be approved and promulgated by the COMPRES?

# Possible workshop

### V. Prakapenka

I would still prefer to have face-to-face discussion in depth of 1) and 2) then propose/define versions for 3). Although agree that 3) and 4) will need more time and should be done as Mark suggested.

### M. Whitaker

I would play devil's advocate similar to Mark. Having a workshop solely on this might be overkill. However, Dan mentioned at COMPRES the possibility of having a more extended workshop regarding software solutions. What if we combined this discussion into part of that type of workshop? 

Have a multi day workshop where we go through DIOPTAS, Pytheos, and perhaps other software solutions. Show what it is they can do and what their limitations are, and follow that with a discussion of community needs and where these solutions should go. It could easily be a three day gathering, and I could see then one of the days devoted to this topic of extensibility and reimagining of the current jcpds file and it's potential usage. 

Am I pipe dreaming, or does this sound like a possible solution that could kill several birds with one air travel requirement?

### D. Shim

I am pursuing a separate data program for COMPRES particularly intended for graduate students and postdocs.  I do not think JCPDS would be the most exciting topic for them.  So I would rather have a separate venue for JCPDS.  

I see the point Mark made.  But I agree more with Jin that we need to talk and brain storm first.  To me, re-unification of the format is not sufficient.  The peak position accuracy from current JCPDS method is not sufficient for the resolution of angle dispersive.  How can we incorporate crystal structure changes and axial ratio changes into the JCPDS, so that we can achieve much needed accuracy of peak position predictions through JCPDS.  This is the key and this would not be achievable without everyone in the same room for 1 day.

Given the discussion so far, I am encouraged how much we can do through email.  However, inevitably this enthusiasm will decay with time if we keep relying on emailing.  So one day high-energy, high-concentration meeting to lay out the plan would give us the highest chance to make this actually happen.  Once we lay out a road map, coding would be way more efficient.

I also feel the pain of traveling.  One we could think about is to do: pre-AGU 1-day meeting, or even video-conference. 

### K. Dziubek

A video conference would be much more suitable to me, since I am afraid I will not be able to go to the US for a one-day JCPDS specific meeting.
 

# Should we have a table of d-spacing, intensity, hkl in HPDF

### J. Zhang

This is a really exciting discussion. 😊 Przemek has made a great summary of the possible information that could be integrated into the new JCPDS data format. This almost makes me feel if we can do this well, this will be our natural high-pressure mineral physics data base. 

However, at the same time, we could also see that there are a lot (really, a lot) we can actually think about to fill in this file.  
Shall we do it step by step (e.g. restrict its use only for displaying diffraction peaks with all parameters needed) or try to have a data file format to include all the possible thermoelastic parameters (e.g. individual single-crystal elastic moduli)?

If we restrict the use only for displaying diffraction peaks with all parameters needed, adding the information like space group will definitely be very helpful..... Eventually, we probably would like to have everything included... but at the same time, I could imagine, this will be a huge amount of work.

Mark's point #1, might be the most important question we need to think and discuss for now....



### K. Dziubek

One question I would like to ask Przemek and the software developers: Przemek made a suggestion that d-spacing info for diffraction peaks is redundant and can be actually removed. While calculating the peak positions for given unit cell and space group (concerning also systematic absences) is rather trivial, calculating peak intensities require giving the specific chemical composition (think about difficult cases as e.g. non-stoichiometric phases) and requires some maths to calculate structure factors for individual reflections. It is not a problem to remove the list of reflections from the JCPDS files, but the question remains if the routines for calculating the reflection intensities could be easily introduced into existing software.