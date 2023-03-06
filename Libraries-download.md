 The following libraries can be downloaded and included in a standard OpenSees executable placing the .dll file in the same folder.

* **Macroelement3d.dll**: implementation of the macroelement. Does not need the download of further material ([download library 64bit/Win](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/x64/Release/Macroelement3d.dll) --- [build](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/element/cpp/Macroelement3d/Macroelement3d))

* **CompressionDamage1d.dll** - Tremuri material model, to be used in combination with a fibre section ([download library 64bit/Win](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/material/cpp/CompressionDamage1d/x64/Release/CompressionDamage1d.dll) --- [build](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/material/cpp/CompressionDamage1d/CompressionDamage1d))

* **TensionDamage1d.dll** - no-crushing material with limited tensile strength, for wall-to-wall connections ([download library 64bit/Win](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/material/cpp/TensionDamage1d/x64/Release/TensionDamage1d.dll) --- [build](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/material/cpp/TensionDamage1d/TensionDamage1d))

* **BeamFrictionSupport.dll** - frictional beam support model ([download library 64bit/Win](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/material/cpp/BeamFrictionSupport/x64/Release/BeamFrictionSupport.dll) --- [build](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/material/cpp/BeamFrictionSupport/BeamFrictionSupport))

* **CohesionFriction3d.dll** - nD material for unit-to-unit connections in aggregates ([download library 64bit/Win](https://github.com/eesd-epfl/OpenSees/blob/master/DEVELOPER/material/cpp/FrictionCohesion3d/Final/CohesionFriction3d.dll) --- [build](https://github.com/eesd-epfl/OpenSees/tree/master/DEVELOPER/material/cpp/FrictionCohesion3d))

Alternatively, the all previous libraries are already included in the OpenSees executable provided here. In addition, the executable includes the OrthotropicMembraneSection and NoTensionSection3d commands, and allows for the use of non-symmetric tangent stiffness in ND-zeroLength elements.

* **OpenSees** executable ([download binary 64bit/Win](https://github.com/FrancescoVanin/OpenSees/blob/master/Win64/bin/OpenSees.exe) --- [build](https://github.com/FrancescoVanin/OpenSees/tree/master/Win64))

NOTE: if the executable is not built through the Visual Studio project, additional files to include are lisetd [here](https://github.com/FrancescoVanin/OpenSees/blob/master/Win64/README_additionalIncludes.txt). 


<p>
  &nbsp;
</p>

<p>
  <strong><a href="https://github.com/FrancescoVanin/OpenSees/wiki">home</a></strong>
</p>
