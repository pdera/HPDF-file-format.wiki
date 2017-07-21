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
