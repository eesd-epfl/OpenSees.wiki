Used to ask a recorder to the **_in-plane shear spring_**.


Any output that an [nDMaterial](http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command) can handle can be requested (standard: “stress”, “strain”). Only the first two directions of the nDMaterial are used, but the output can be longer if the dimension of the material is bigger than 2. The [implemented shear models](https://github.com/FrancescoVanin/OpenSees/wiki/Shear-response) have a dimension 2, where the first element is the axial response and the second is the shear response.

<p>
Further outputs that can be asked, only to the shear models implemented in the Macroelement, are the four terms of the stiffness matrix (<em>k<sub>11</sub></em>,<em>k<sub>12</sub></em>,<em>k<sub>21</sub></em>,<em>k<sub>22</sub></em>, flag <i>“tangent”</i>) and the state variables defining the shear response. The flag to be use for both is <i>“state”</i> or <i>“stateVariables”</i>. In the case of the Gambarotta-Lagomarsino model the output is the current value of the parameter &#945;, defining the shear damage, that is >1 in the postpeak range. For the model presented in the paper, it is the current value of <em>x</em>, with similar meaning.
</p>

```
# only for NoTensionSection3d    
# only for GambarottaLagomarsino or ShearDamage    
recorder Element -file "fName1" -ele $eTag shear tangent  
recorder Element -file "fName2" -ele $eTag shear state
```

<p>
  &nbsp;
</p>


[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 

