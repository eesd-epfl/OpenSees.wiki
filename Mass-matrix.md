## Consistent mass matrix

<p>
Considering the displacement field deriving from the kinematics of the macrolement, it is possible to express its consistent mass matrix, which is not diagonal. With respect to the ordering of dofs described in the [macrolement formulation](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-formulation), the consistent mass matrix is (where <em>&#961</em> is the material density, <em>H</em> is the total length of the macroelement, and <em>A</em> its cross-section area):
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/08_MassConsistent.JPG" height="160" /><\p>


The matrix is computed assuming that the mass is concentrated along the element height. Being the matrix non diagonal, its use is advisable in any case in which a non-diagonal mass matrix does not introduce issues in the solution of the nonlinear problem. Check the applicability when combined with particular solvers, or when explicit algorithms, that could be significantly accelerated if the mass matrix is diagonal, are used. For standard applications, with a GenSparse solver, and with a Newmark implicit scheme that would anyway require a new factorisation at every iteration, the consistent mass matrix is surely applicable and advised.


## Lumped mass matrix

The lumped masses to apply to all translational degrees of freedom, for prismatic elements, are assigned automatically if the user does not specify a consistent mass matrix. They are obtained as:

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/08_MassLumpedPier.JPG" height="140" /><\p>

If the element is a gable, nodal masses are automatically assigned, ensuring a correct total mass and overturning moments at the middle and base interfaces. The same set of masses is applied both for consistent mass matrix or standard mass matrix. The resulting lumped mass matrix is:

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/08_MassLumpedGable.JPG" height="160" /><\p>

If needed, the corresponding command assigning manually the translational mass is the one in the following. Rotational masses are not assigned here.


```
# total mass of the gable   
set   M       [expr 1./2.*$rho*$L*$t*$h]   

mass  $iNode  [expr $M*5./12.] [expr $M*5./12.] [expr $M*5./12.]  0.  0.  0.  
mass  $eNode  [expr $M*6./12.] [expr $M*6./12.] [expr $M*6./12.]  0.  0.  0.  
mass  $jNode  [expr $M*1./12.] [expr $M*1./12.] [expr $M*1./12.]  0.  0.  0.
```

<p>
  &nbsp;
</p>

[back to fiber section element definition](https://github.com/FrancescoVanin/OpenSees/wiki/Fibre-section-macroelement-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
