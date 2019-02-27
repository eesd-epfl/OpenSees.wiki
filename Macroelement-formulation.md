The macroelement is formulated as a one-dimensional element defined by three nodes in the three-dimensional space. It consists of an assemblage of two panels subjected to shear deformations separated by three nonlinear sections accounting for axial deformations.

The shear response is controlled by a non-linear interface located at mid-height of the element, in which all shear deformations of the two panels are lumped. The shear model is coupled, in terms of forces, to the axial response as it accounts for the axial load that acts on the mid-section. For describing the shear response, any [nd Opensees material](http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command) can be used that couples the shear to the axial load. As not many were available when the macro-element was developed, some have been implemented; see information [here](https://github.com/FrancescoVanin/OpenSees/wiki/Shear-response).

In order to decouple shear deformations from the axial ones and avoid iterative element determination procedures, a zero-dilatancy behaviour of the shear interface is postulated.

The flexural response is described by the three sections, that can model coupled in-plane and out-of-plane rocking. The uplift related to the rocking response can be properly described by suitable sectional models. 

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/scheme_defModes.JPG" width="550" /> <\p>