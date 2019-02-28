The material model implmented for shear is a damage model in which the sections is divided into two parts, on damaged, that can carry only frictional forces and can develop plastic strains, and one that remains undamaged. The splitting of the section in the two portions is rules by a damage evolution law.

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/03_shearArea.JPG" height="25" /><\p>

<p>
The material model does not aim at providing the modelling of the local response, it rather describes phenomenologically the shear response of a masonry wall. The damage law, therefore, was defined in order to obtain the desired force envelope. The law is depends on the the parameters <em>c</em> and <em>&#956<sub>0</sub></em>, that define the force capacity through a Mohr-Coulomb friction criterion:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/04_shearMaxForce.JPG" height="28" /><\p>

<p>
Where <em>N</em> is the axial load acting at midheight (considered here positive in compression). The parameter <em>G<sub>c</sub></em> controls the prepeak stiffness reduction after nonlinearity is attained (similarly to [Penna et al., 2014](https://onlinelibrary.wiley.com/doi/full/10.1002/eqe.2335)). The post-peak behaviour is linearly softening, with a strength loss of <em>&#958;V<sub>max</sub></em> at the drift fixed by <em>s<sub>ξ</sub></em>. It is postulated that the cohesive strength contribution as well as a part of the frictional contribution can undergo damage. The imposed damage law depends on a damage variable <em>x</em>, that can be exported, which is equal to 1 at peak force. After complete damage evolution, a residual strength capacity <em>V<sub>res</sub></em> is maintained.
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/05_shearResCapacity.JPG" height="28" /><\p>

<p>
Complete or partial loss of the lateral load bearing capacity can be controlled by a drift criterion, potentially dependent on the axial load ratio and the shear span, to be attached to the element. The parameter <em>&#956;<sub>R</sub></em> controls the residual force capacity and, more importantly, the shape of the hysteresis loops, which become more “fat” when the residual friction increases.
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/shear_Response.jpg" width="650" /><\p>

Details on the shear model formulation, as well as on the flexural model are presented in the paper, to which the reader is referred. 

<p>
  &nbsp;
</p>

[to Gambarotta-Lagomarsino model](https://github.com/FrancescoVanin/OpenSees/wiki/Gambarotta-Lagomarsino-model)      / 
    [back to standard element definition](https://github.com/FrancescoVanin/OpenSees/wiki/Standard-element-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
