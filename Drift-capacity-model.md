When not directly simulated by the adopted sectional models, the loss of lateral force capacity for increasing drift demand can be captures through appropriate drift models attached to the macroelement. Such models impose force-drop, prescribed by the user, after a drift criterion is attained, defined differently for flexural and shear flailure modes. 

<p>
The two shear drift <em>&#948<sub>SH</sub></em> and shear drift <em>&#948<sub>FL</sub></em> are defined as a function of the basic displacements as:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/09_driftModel1.JPG" height="85" /><\p>

<p>
The drift models attached to the element can account for a drift capacity reduction with increasing axial load ratio and for a dependency on the shear span <em>H<sub>0</sub></em>. They are expressed in the general form:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/09_driftModel2.JPG" height="45" /><\p>

<p>
The functions <em>f<sub>1</sub>(&#963<sub>0</sub>/f<sub>c</sub>)</em> and <em>f<sub>2</sub>(&#963<sub>0</sub>/f<sub>c</sub>)</em> can be defined by the user as piecewise linear functions, including the case of a constant drift capacity for all axial load ratios. The dependency on the shear span can be accounted for <em>&#946</em>>0, or deactivated if <em>&#946</em>=0.
</p>

<p>
The loss of axial load bearing capacity is assumed to happen for a higher drift demand. The drift <em>&#948<sub>AC</sub></em> defining axial load collapse is obtained by multiplication of the drift model for loss of horizontal load capacity <em>&#948<sub>HC</sub></em> times a user defined factor <em>&#945<sub>AC/HC</sub></em>. If such factor is not imposed, the element does not model any loss of axial load bearing capacity.
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/09_driftModel3.JPG" height="35" /><\p>


<p>
  &nbsp;
</p>


[to drift capacity model definition](https://github.com/FrancescoVanin/OpenSees/wiki/Drift-capacity-model-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
