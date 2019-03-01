All information about the installation of OpenSees on a new machine can be found in the [OpenSees website](http://opensees.berkeley.edu/OpenSees/user/download.php) via [registration](http://opensees.berkeley.edu/community/ucp.php?mode=register). The binaries of the developed libraries provided [here](https://github.com/FrancescoVanin/OpenSees/wiki/Libraries-download) were compiled for the 64-bit version. 

The download of a new copy of the OpenSees executable is not necessary, unless new sectional models ([noTensionSection3d](https://github.com/FrancescoVanin/OpenSees/wiki/Material-section-definition#tremuri-section-model), [OrthotropicMembraneSection](https://github.com/FrancescoVanin/OpenSees/wiki/Orthotropic-membrane)) are called through a "section" command. In this case it is neccessary to download the [OpenSees executable](https://github.com/FrancescoVanin/OpenSees/blob/master/Win64/bin/OpenSees.exe) here. The binary of a 64-bit version built for a Windows machine is provided. 

NOTE: for using this executable (or building a new one) the Tcl library to be installed must be version 8.6 (version 8.5 is instead required for the executable that can downloaded from the OpenSees website). If present, the older version can be uninstalled with 'C:\Tcl\lib\ppm\log\activetcl8.5-thread\uninstall.exe' and the updated version [downloaded here](https://www.activestate.com/products/activetcl/downloads).

The download of the whole source code is not required unless it is necessary to build a new executable. In this case, a list of the modified files and the additional files to include is provided [here](https://github.com/FrancescoVanin/OpenSees/blob/master/Win64/README_additionalIncludes.txt). 

<p>
  &nbsp;
</p>

[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 