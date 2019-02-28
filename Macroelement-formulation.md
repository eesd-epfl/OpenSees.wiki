The macroelement is formulated as a one-dimensional element defined by three nodes in the three-dimensional space. It consists of an assemblage of two panels subjected to shear deformations separated by three nonlinear sections accounting for axial deformations.

The shear response is controlled by a non-linear interface located at mid-height of the element, in which all shear deformations of the two panels are lumped. The shear model is coupled, in terms of forces, to the axial response as it accounts for the axial load that acts on the mid-section. For describing the shear response, any [nd Opensees material](http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command) can be used that couples the shear to the axial load. As not many were available when the macro-element was developed, some have been implemented; see information [here](https://github.com/FrancescoVanin/OpenSees/wiki/Shear-response).

In order to decouple shear deformations from the axial ones and avoid iterative element determination procedures, a zero-dilatancy behaviour of the shear interface is postulated.

The flexural response is described by the three sections, that can model coupled in-plane and out-of-plane rocking. The uplift related to the rocking response can be properly described by suitable sectional models. 

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/scheme_defModes.JPG" width="550" /> <\p>

The element is defined by three nodes, located at the extremities and at mid-height. These nodes are standard three-dimensional nodes with degrees of freedom that describe three displacements and three rotations in space. The internal node <em>e</em> defines the three displacements of the extremities of, respectively, block A and B. The local degrees of freedom become:

![f1]

![f2]

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/scheme_uLocal.JPG" width="550" /> <\p>

From the vector of local displacements the 11 displacements defining the shear deformations of the panels and the displacements at the zero-length sections ($latex u_{basic}$) can be obtained through compatibility equations. To avoid the complexity of the co-rotational formulation, still accounting for second-order effects for moderate displacements, a p-Delta formulation can be obtained through a second-order Taylor-series expansion of exact compatibility equations.

![f3]



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=u_%7Blocal%7D%3D%5Cleft%5Bu_i%2Cv_i%2Cw_i%2C%5Cvarphi_%7Bxi%7D%2C%5Cvarphi_%7Byi%7D%2C%5Cvarphi_%7Bzi%7D%2Cu_j%2Cv_j%2Cw_j%2C%5Cvarphi_%7Bxj%7D%2C%5Cvarphi_%7Byj%7D%2C%5Cvarphi_%7Bzj%7D%2Cu_A%2Cv_A%2Cw_A%2Cu_B%2Cv_B%2Cw_B%5Cright%5D%5ET

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=q_%7Blocal%7D%3D%5Cleft%5BN_i%2CV_%7Byi%7D%2CV_%7Bzi%7D%2CT_%7Bxi%7D%2CM_%7Byi%7D%2CM_%7Bzi%7D%2CN_j%2CV_%7Byj%7D%2CV_%7Bzj%7D%2CT_%7Bxj%7D%2CM_%7Byj%7D%2CM_%7Bzj%7D%2CN_%7BeA%7D%2CV_%7ByA%7D%2CV_%7BzA%7D%2CN_%7BeB%7D%2CV_%7ByB%7D%2CV_%7BzB%7D%5Cright%5D%5ET

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=%7Bu_%7Bbasic%7D%7D%5E%7B(P-%5CDelta)%7D%3D%5Cbegin%7Bbmatrix%7Dd_1%5C%5C%5Cvarphi_%7Bz1%7D%5C%5C%5Cvarphi_%7By1%7D%5C%5Cd_2%5C%5C%5Cvarphi_%7Bz2%7D%5C%5C%5Cvarphi_%7By2%7D%5C%5Cd_3%5C%5C%5Cvarphi_%7Bz3%7D%5C%5C%5Cvarphi_%7By3%7D%5C%5Cs_y%5C%5Cs_z%5C%5C%5Cvarphi_%7Btors%7D%5Cend%7Bbmatrix%7D%3D%5Cbegin%7Bbmatrix%7Du_%7BeA%7D-u_i%2B%5Cfrac%7B(v_%7BeA%7D-v_i)%5E2%2B(w_%7BeA%7D-w_i)%5E2%7D%7BH%7D%5C%5C3%5Cend%7Bbmatrix%7D




{u_{basic}}^{(P-\Delta)}=\begin{bmatrix}d_1\\\varphi_{z1}\\\varphi_{y1}\\d_2\\\varphi_{z2}\\\varphi_{y2}\\d_3\\\varphi_{z3}\\\varphi_{y3}\\s_y\\s_z\\\varphi_{tors}\end{bmatrix}=\begin{bmatrix}u_{eA}-u_i+\frac{(v_{eA}-v_i)^2+(w_{eA}-w_i)^2}{H}\\3\end{bmatrix}

\begin{bmatrix}u_{eA}-u_i+\frac{(v_{eA}-v_i)^2+(w_{eA}-w_i)^2}{H}\\-\varphi_{zi}-(v_{eA}-v_i)\frac{2}{H}\\-\varphi_{yi}-(w_{eA}-w_i)\frac{2}{H}\\-u_{uA}+u_{eB}\\(-v_{eA}-v_{eB}+v_i+v_j)\frac{2}{H}\\(w_{eA}+w_{eB}-w_i-w_j)\frac{2}{H}\\-u_{eB}+u_j+\frac{(v_{eB}-v_j)^2+(w_{eB}-w_j)^2}{H}\\\varphi_{zj}+(v_{eB}-v_j)\frac{2}{H}\\\varphi_{yj}+(w_{eB}-w_j)\frac{2}{H}\\v_{eB}-v_{eA}\\w_{eB}-w_{eA}\\\varphi_{xj}-\varphi_{xi}\end{bmatrix}

