Any uniaxial model can be used in combination with the macroelement, if the coupling between _**axial load and shear force capacity is disregarded**_, through the flag "[fiberSectionShearModel1d](https://github.com/FrancescoVanin/OpenSees/wiki/Fibre-section-macroelement-definition)". Among existing uniaxial models, the Ibarra–Medina–Krawinkler model can be used to simulate all the main features of the complex hysteretic shear response of a masonry wall in shear. 

A complete description of the model, developed for simulating moment-rotation relationships in steel and concrete members modelled through concentrated plasticity approaches, is given in [Ibarra et al. (2005)](https://onlinelibrary.wiley.com/doi/abs/10.1002/eqe.495). Further detail are provided in the [OpenSees documentation](http://opensees.berkeley.edu/wiki/index.php/Modified_Ibarra-Medina-Krawinkler_Deterioration_Model_with_Peak-Oriented_Hysteretic_Response_(ModIMKPeakOriented_Material)) and the references reported there. A useful [video tutorial](https://www.youtube.com/watch?v=YHBHQ-xuybE&feature=youtu.be) by prof. D. Lignos is also provided. 

The "peak-oriented" version of the model can be used, or alternatively a second one capturing also the pinching response, if this aspect is relevant. The hysteretic response is defined by 23 parameters, many of which would need extensive calibration based on experimental data—particularly the parameters defining the cyclic loading strength/stiffness degradation.

However, if cyclic degradation phenomena are not accounted for, the whole response depends solely on the backbone curve (which therefore must represent the cyclic response envelope), that can be defined based on few parameters directly derived from code provisions, literature, or reasonable assumptions. The following code presents a simple calibration a the Ibarra–Medina–Krawinkler model for masonry elements, assuming already that the response is symmetric (for the generic definition of the model refer to its documentation).  


```
uniaxialMaterial ModIMKPeakOriented $matTag $G $as $as $Vy -$Vy \
                                    $Lambda_S $Lambda_C $Lambda_A $Lambda_K \
                                    $c_S $c_C $c_A $c_K \
                                    $theta_p $theta_p $theta_pc $theta_pc  \
                                    $Res $Res $theta_u $theta_u $D $D
```
<p>
  Where:
</p>

<table>
    <tr>
      <td>matTag</td>
      <td>tag of the material model</td>
    </tr>
    <tr>
      <td>G</td>
      <td>elastic shear modulus</td>
    </tr>
    <tr>
      <td>Vy, as</td>
      <td>shear force at "yielding" and hardening ratio after yielding (i.e. the ratio between the tangent stiffness after and before the yielding point)</td>
    </tr>
    <tr>
      <td>Lambda_S, Lambda_C, Lambda_A, Lambda_K</td>
      <td>Cyclic deterioration parameters corresponding, respectively, to deterioration of strength, postpeak strength, reloading stiffness, and unloading stiffness. The set (0, 1, 0, 0) can be used to disable cyclic deterioration (Lambda_C must not be 0).</td>
    </tr>
    <tr>
      <td>c_S, c_C, c_A, c_K</td>
      <td>Rate of strength deterioration for the 4 modes. Use the set (1, 1000, 1, 1)  if the effect of postpeak strength deterioration must be hidden; use 1 instead for all if the effect is modelled.</td>
    </tr>
    <tr>
      <td>theta_p</td>
      <td>Displacement at peak force, minus the yielding displacement</td>
    </tr>
    <tr>
      <td>theta_pc</td>
      <td>Displacement at "zero" postpeak capacity, minus the displacement at peak force</td>
    </tr>
    <tr>
      <td>Res</td>
      <td>Residual strength ratio (reasonably 10-30%, or more for spandrel elements)</td>
    </tr>
    <tr>
      <td>D</td>
      <td>Asymmetric deterioration parameter, use 1</td>
    </tr>
</table>

<p>
If the backbone is defined in terms of maximum force <em>V<sub>max</sub></em>, force at cracking <em>V<sub>y</sub></em> (which can be assumed equal, if no indication is available, to <em>V<sub>max</sub></em>), and drifts at peak force <em>&#948<sub>max</sub></em> and drift at a force drop <em>&#958</em>, <em>&#948<sub>u</sub></em>, with <em>&#958</em> usually assumed equal to 20%. These parameters are defined as (for a height <em>h</em> of the element):
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/07_IMK_translation.JPG" height="120" /><\p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/shear_envelope_IMK.jpg" width="650" /><\p>

The input file for obtaining these figures can be [downloaded here](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_shear_Generic.tcl). The definition of all parameters of the shear model is given in the input file as a function of the parameters defining the standard shear model of the macroelement.


<p>
  &nbsp;
</p>

[back to fiber section element definition](https://github.com/FrancescoVanin/OpenSees/wiki/Fibre-section-macroelement-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 

