When not directly simulated by the adopted sectional models, the loss of lateral force capacity for increasing drift demand can be captures through appropriate drift models attached to the macroelement. Such models impose force-drop, prescribed by the user, after a drift criterion is attained, defined differently for flexural and shear flailure modes. 

<p>
The two shear drift <em>&#948<sub>SH</sub></em> and shear drift <em>&#948<sub>FL</sub></em> are defined as a function of the [basic displacements](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-formulation) as:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/09_driftModel1.JPG" height="80" /><\p>

<p>
The drift models attached to the element can account for a drift capacity reduction with increasing axial load ratio and for a dependency on the shear span <em>H<sub>0</sub></em>. They are expressed in the general form:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/09_driftModel2.JPG" height="40" /><\p>



<p>
  &nbsp;
</p>


[to sectional response](https://github.com/FrancescoVanin/OpenSees/wiki/Sectional-response)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
