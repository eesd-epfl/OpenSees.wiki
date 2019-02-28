The macroelement implementation is defined in the library Macroelement3d.dll ([download binary](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/x64/Release/Macroelement3d.dll) or [build the library](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/element/cpp/Macroelement3d/Macroelement3d)). Different input structures are available to make the definition more straightforward for the use of the macroelement in different contexts. The first part of the input string, defining the geometry, is common to all input formats:

```
element Macroelement3d $eTag $nI $nJ $nE $aX $aY $aZ $oopX $oopY $oopZ <-flags>
```




<p>
  &nbsp;
</p>


[to material/section definition](https://github.com/FrancescoVanin/OpenSees/wiki/Material-section-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
