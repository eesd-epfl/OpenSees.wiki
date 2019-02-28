Two shear models can be attached to the macroelement to model the loss, or the reduction, of the lateral strength for increasing drift demand. they apply independent drift criteria for shear and for flexural failure.

The drift model can be specified in the form of a piecewise linear function of the axial load ratio, and can account for a dependency on the shear span (see the formulation for details). Such functions are imposed through the corner coordinates pairs, and can contain an unlimetes number of branches.

```
-driftShear    $sigma0/fc_1 $du_1 $sigma0/fc_2 $du_2 ... $beta <$fcLt>  
-driftFlexure  $sigma0/fc_1 $du_1 $sigma0/fc_2 $du_2 ... $beta <$fcLt>
```




[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 