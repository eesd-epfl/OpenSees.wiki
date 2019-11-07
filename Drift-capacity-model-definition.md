Two shear models can be attached to the macroelement to model the loss, or the reduction, of the lateral strength for increasing drift demand. they apply independent drift criteria for shear and for flexural failure.

The drift model can be specified in the form of a piecewise linear function of the axial load ratio, and can account for a dependency on the shear span (see the [formulation](https://github.com/FrancescoVanin/OpenSees/wiki/Drift-capacity-model) for details). Such functions are imposed through the corner coordinates pairs, and can contain an unlimited number of branches.

```
-driftShear    $sigma0_fc_1 $du_1 $sigma0_fc_2 $du_2 ... $beta <$fcLt>  
-driftFlexure  $sigma0_fc_1 $du_1 $sigma0_fc_2 $du_2 ... $beta <$fcLt>
```

Where:

<table>
    <tr>
      <td>sigma0_fc_1, sigma0_fc_2, ...</td>
      <td>Axial load ratio of points 1,2,.. defining the drift model</td>
    </tr>
    <tr>
      <td>du_1, du_2, ...</td>
      <td>Drift corresponding to the axial load ratios sigma0/fc_1,&nbsp;sigma0/fc_2, ...</td>
    </tr>
    <tr>
      <td>fcLt</td>
      <td>product of the compressive strength <em>f<sub>c</sub></em> times the section area <em>A=Lt</em>. Must be omitted in all cases, except when the flags &quot;fiberSection&quot;,&nbsp;&quot;fiberSectionShearModel1d&quot;, or &quot;custom&quot; are used.&nbsp;</td>
    </tr>
    <tr>
      <td>beta</td>
      <td>Parameter <em>&#946</em> as defined <a href="https://github.com/FrancescoVanin/OpenSees/wiki/Drift-capacity-model">here</a>.</td>
    </tr>
</table>

<p>
  The axial load ratio/drift capacity relations should be defined for the whole domain [0,1] of the axial load ratio. If incomplete relations are given, a constant drift capacity is assumed for the remaining part of the domain, equal to the closest given value. As an example, a drift model as the one in the figure, fitted on a sample of 35 drift capacities obtained from shear and compression tests on stone masonry walls of irregular/slightly regular typologies (see <a href="https://link.springer.com/article/10.1007%2Fs10518-017-0188-5">Vanin et al., 2017</a> for details), can be imposed as:
</p>

```
-driftShear 0.0 0.015  0.3 0.003  1.0 -driftFlexure  0.0 0.015  0.3 0.003 1.0
```
<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/driftModel.JPG" width="350" /><\p>

<p>
Such model, which is given as an example and is not meant to be extended directly to other masonry typologies, is&nbsp;defined imposing <em>&#946</em>=1 and a function in the form:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/09_driftModel4.JPG" height="70" /><\p>

A constant drift capacity for all axial load ratios is obtained through the simpler definition, if only one parameter is given:


```
-driftShear $driftS $beta -driftFlexure $driftF $beta 
```
<p>
The loss of axial load bearing capacity can be modelled as well through a drift criterion. It is assumed that the drift criterion governing the axial collapse can be obtained multiplying the drift criterion related to the loss of lateral force capacity by a factor <em>&#945<sub>ACHC</sub></em> defined as:
</p>

```
-AxialCollapseRatio $alphaAC_HC 
```

If no factor is specified, the element maintains its axial load bearing capacity for any imposed drift. As a standard option, after attainement of the drift criteria defining the loss of lateral or axial load bearing capacity, the response of the element in the corresponding directions is cancelled. The user can however impose a factor for multiplying the resisting forces, to model a partial force reduction:


```
-failureFactor $failureFactor 
```

If the flags "failureFactorFlexure" or "failureFactorShear" are used, different factors can be specified for shear and flexural failure.


<p>
  &nbsp;
</p>

<p>
  &nbsp;
</p>


[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
