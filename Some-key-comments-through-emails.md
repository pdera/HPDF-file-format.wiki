# The first email D. Shim sent out

Hi Mark, Clemens, Vitali, Bin, Przemek, Jin:

Subsets of us have discussed the issues of diverging JCPDS file formats in recent years. The format changes are more like patch solutions than permanent adaptable solutions.

Therefore, I feel we need to chat about better and unified way to do this with you, because you have been involved in developments of some important softwares based on JCPDS.  Here are questions I want to raise.

- Can we use existing data formats, such as CIF, XML, YAML, or any other?  I am not sure we can add information to CIF.  Do you know any formats developed for materials properties?

- What kind of information do we need to put in there? and How?  Thermal parameters, electronic contributions, and anharmonic effects.  I recently wrote a code to deal with these EOS terms (https://github.com/SHDShim/pytheos).  But we need a unified format to use such modules.  Also, we know K and K’ for different EOSs are different.  So the file should also contain information on correct equation to use.

- Need for certified database.  I have my GitHub site for this.  But the format may not be compatible with yours (https://github.com/SHDShim/JCPDS).

- What kind of flexibility do we need?  We should be able to change the axial ratios.  Bridgmanite has axial ratios which change with pressure and temperature.  We should be able to tweak K0, K0’, and even volume.

- Should we use CIF directly rather than table values of intensity from 1 bar diffraction pattern?  Should we have a separate EOS data file and packaging it together with CIF?

- Do you think we need to get together and have one day workshop on this?  Asking COMPRES support?

- Should we drop the name JCPDS?  I believe the name is reserved for the JCPDS cards and books.  Don’t want to deal with legal issue…

- Should we develop python reader/writer/calculator for new JCPDS together and use it in all of our softwares?

- Did I accidentally leave out any important people to invite to this discussion?

Thanks.

Dan


# Which format? XML, JSON, YAML?

### C. Prescher

(1) Dioptas can create jcpds files from cif files on every platform (Dan's solution is based on pymatgen which does not work on windows). When you load a cif file it will ask for an intensity cutoff and d-spacing cutoff (to basically remove low intensity peaks and unnecessary small d-spacings). To get a jcpds, it just needs to be saved after. I also think that the editor in Dioptas can be made stand alone, so that it can be used as a general jcpds editor.
  (2) I personally do not like xml, because it has the strange concept of attributes and values, which is not needed for this case in my opinion. I would vote for JSON. Those are basically text files of nested python dictionaries and can be read very easily in almost any language.The file Mark wrote in jcpds and xml would look like this by just a basic conversion:

```
{
    'VERSION': 4,
    'COMMENT': 'CaO, EOS by Richet et al., 1988',
    'K0': 111.000,
    'K0P': 4.20000,
    'SYMMETRY': 'CUBIC',
    'A':4.8106,
    'VOLUME': 111.3256,
    'ALPHAT': 00.00E0,
    'DIHKL':  [2.7774,  36,  [1,  1,  1]],
    'DIHKL':  [2.4059, 100,  [2,  0,  0]],
    'DIHKL':  [1.7009,  54,  [2,  2,  0]],
    'DIHKL':  [1.4505,  16,  [3,  1,  1]],
    'DIHKL':  [1.3888,  16,  [2,  2,  2]],
    'DIHKL':  [1.2026,   6,  [4,  0,  0]],
    'DIHKL':  [1.1037,   6,  [3,  3,  1]],
    'DIHKL':  [1.0758,  16,  [4,  2,  0]],
    'DIHKL':  [0.9819,  12,  [4,  2,  2]],
    'DIHKL':  [0.9257,   6,  [5,  1,  1]],
    'DIHKL':  [0.8504,   6,  [4,  4,  0]],
    'DIHKL':  [0.8131,  10,  [5,  3,  1]],
    'DIHKL':  [0.8018,  16,  [6,  0,  0]],
 }
```

However, I would make some rearrangements to make it more extensible and useful for different EOS or maybe even multiple in the file:

```
{
    "VERSION": 4,
    "COMMENT": "CaO, EOS by Richet et al., 1988",
    "UNIT_CELL":
    {
        "SYMMETRY": "CUBIC",
        "A":4.8106
    },
    "EOS":
    {
        "TYPE": "BM3,
        "K0": 111.000,
        "K0P": 4.20000,
        "VOLUME": 111.3256,
        "ALPHAT": 00.00E0
    },
    "REFLECTIONS:
    {
        "1":  [2.7774,  36,  [1,  1,  1]],
        "2":  [2.4059, 100,  [2,  0,  0]],
        "3":  [1.7009,  54,  [2,  2,  0]],
        "4":  [1.4505,  16,  [3,  1,  1]],
        "5":  [1.3888,  16,  [2,  2,  2]],
        "6":  [1.2026,   6,  [4,  0,  0]],
        "7":  [1.1037,   6,  [3,  3,  1]],
        "8":  [1.0758,  16,  [4,  2,  0]],
        "9":  [0.9819,  12,  [4,  2,  2]],
        "10":  [0.9257,   6,  [5,  1,  1]],
        "11":  [0.8504,   6,  [4,  4,  0]],
        "12":  [0.8131,  10,  [5,  3,  1]],
        "13":  [0.8018,  16,  [6,  0,  0]]
    }  
 }
```
I also think the reflection list should not have d-spacings because they are easy to calculate and in case multiple EOS are saved in one jcpds, we could choose the V0, a0, b0, etc. based on the EOS. if the indices in the reflection list should be there or not on could certainly discuss.


# CIF versus HPDF

### K. Dziubek

I do not know if the EOS parameters are included in the CIF dictionary,  but I will investigate it and get back to you. In principle there is a fundamental difference between the CIF and JCPDS formats: CIF was adopted as a standard data format for reporting crystal structure determinations (each data block corresponds to one structure determination), while JCPDS files report reference XRD patterns (at T,P = 0, as far as I am concerned) for various materials (one file = one crystal phase). Of course, it does not mean that I am against reporting physicochemical parameters such as the bulk modulus or the thermal expansion coefficient in the CIF file. For example, the descriptors '_chemical_melting_point', '_chemical_optical_rotation' or '_chemical_temperature_decomposition' already exist in the CIF dictionary, so it should be no problem to add also the equation-of-state parameters for the given phase.

thank you very much for your email. Indeed, we are working on the new high pressure CIF dictionary. It will include metadata that often get lost after the experiment and are crucial for the reuse and reinterpretation of raw 2D detector images. In principle, the geometrical description of the pressure cell with respect to the laboratory system of axes will be provided (with details on the cell type, gasket, anvils etc.). We will include also the descriptors on the pressure transmitting medium, pressure measurement method and other useful information that is usually either not provided in the publication or 'hidden' somewhere in the text or supporting information.

I know the jcpds format quite well, since I am a frequent user of Dioptas (I have noticed that Clemens Prescher is among the email recipients). In principle, it is a nice file format for estimating expected peak positions, but not an experimental data format per se. Of course, I will be glad to offer you my advice on updating the jcpds format.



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

# Should we have a table of d-spacing, intensity, hkl in HPDF

### B. Chen

That’s very good discussion. One thing worth mentioning is whether we would like to have DIHKL list for the JCPDS file. If we extend the CIF format to include the eos information, the DIHKL values is not needed because the values can be calculated using the information available in the CIF file. However, there are scenarios some users may want to edit the DIHKL list (i.e., deleting some low intensity peaks for clarity in the plot). If we choose to keep the DIHKL list, their values will need to cross checked from the lattice parameters in the file.

One day workshop on this important issue is a good idea.

- Should we use CIF directly rather than table values of intensity from 1 bar diffraction pattern?  Should we have a separate EOS data file and packaging it together with CIF?
About this question, I like the idea of a separate EOS data file and packaging it together with CIF. The table values of intensity from 1 bar diffraction pattern can be optional and included in the separate EOS data file. There may be scenarios that we do not have structural resolution to an unknown mineral, but the d-spacing and intensity information is available from the x-ray diffraction pattern. 


### J. Zhang

This is a really exciting discussion. 😊 Przemek has made a great summary of the possible information that could be integrated into the new JCPDS data format. This almost makes me feel if we can do this well, this will be our natural high-pressure mineral physics data base. 

However, at the same time, we could also see that there are a lot (really, a lot) we can actually think about to fill in this file.  
Shall we do it step by step (e.g. restrict its use only for displaying diffraction peaks with all parameters needed) or try to have a data file format to include all the possible thermoelastic parameters (e.g. individual single-crystal elastic moduli)?

If we restrict the use only for displaying diffraction peaks with all parameters needed, adding the information like space group will definitely be very helpful..... Eventually, we probably would like to have everything included... but at the same time, I could imagine, this will be a huge amount of work.

Mark's point #1, might be the most important question we need to think and discuss for now....



### K. Dziubek

One question I would like to ask Przemek and the software developers: Przemek made a suggestion that d-spacing info for diffraction peaks is redundant and can be actually removed. While calculating the peak positions for given unit cell and space group (concerning also systematic absences) is rather trivial, calculating peak intensities require giving the specific chemical composition (think about difficult cases as e.g. non-stoichiometric phases) and requires some maths to calculate structure factors for individual reflections. It is not a problem to remove the list of reflections from the JCPDS files, but the question remains if the routines for calculating the reflection intensities could be easily introduced into existing software.