The macroelement is formulated as a one-dimensional element defined by three nodes in the three-dimensional space. It consists of an assemblage of two panels subjected to shear deformations separated by three nonlinear sections accounting for axial deformations.

The shear response is controlled by a non-linear interface located at mid-height of the element, in which all shear deformations of the two panels are lumped. The shear model is coupled, in terms of forces, to the axial response as it accounts for the axial load that acts on the mid-section. For describing the shear response, any [nd Opensees material](http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command) can be used that couples the shear to the axial load. As not many were available when the macro-element was developed, some have been implemented; see information [here](https://github.com/FrancescoVanin/OpenSees/wiki/Shear-response).

In order to decouple shear deformations from the axial ones and avoid iterative element determination procedures, a zero-dilatancy behaviour of the shear interface is postulated.

The flexural response is described by the three sections, that can model coupled in-plane and out-of-plane rocking. The uplift related to the rocking response can be properly described by suitable sectional models. 

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/scheme_defModes.JPG" width="550" /> <\p>

The element is defined by three nodes, located at the extremities and at mid-height. These nodes are standard three-dimensional nodes with degrees of freedom that describe three displacements and three rotations in space. The internal node <em>e</em> defines the three displacements of the extremities of, respectively, block A and B. The local degrees of freedom become:
<p>
  $inline\boldsymbol{u_{local}}= \left[ u_i, v_i, w_i, \varphi_{xi}, \varphi_{yi}, \varphi_{zi}, \hspace{0.8cm} u_j, v_j, w_j, \varphi_{xj}, \varphi_{yj}, \varphi_{zj}, \hspace{0.8cm} u_A, v_A, w_A, u_B, v_B, w_B \right]&nbsp;^T \\ \boldsymbol{q_{local}} = \left[ N_i, V_{yi}, V_{zi}, T_{xi}, M_{yi}, M_{zi}, \hspace{0.2cm} N_j, V_{yj}, V_{zj}, T_{xj}, M_{yj}, M_{zj}, \hspace{0.2cm} N_{eA}, V_{yA}, V_{zA}, N_{eB}, V_{yB}, V_{zB} \right] ^T$
</p>
