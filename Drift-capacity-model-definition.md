Two shear models can be attached to the macroelement to model the loss, or the reduction, of the lateral strength for increasing drift demand. they apply independent drift criteria for shear and for flexural failure.

The drift model can be specified in the form of a piecewise linear function of the axial load ratio, and can account for a dependency on the shear span (see the [formulation](https://github.com/FrancescoVanin/OpenSees/wiki/Drift-capacity-model) for details). Such functions are imposed through the corner coordinates pairs, and can contain an unlimited number of branches.

```
-driftShear    $sigma0/fc_1 $du_1 $sigma0/fc_2 $du_2 ... $beta <$fcLt>  
-driftFlexure  $sigma0/fc_1 $du_1 $sigma0/fc_2 $du_2 ... $beta <$fcLt>
```

Where:

<table>
    <tr>
      <td>sigma0/fc_1, sigma0/fc_2, ...</td>
      <td>Axial load ratio of points 1,2,.. defining the drift model</td>
    </tr>
    <tr>
      <td>du_1, du_2, ...</td>
      <td>Drift corresponding to the axial load ratios sigma0/fc_1,&nbsp;sigma0/fc_2, ...</td>
    </tr>
    <tr>
      <td>fcLt</td>
      <td>product of the compressive strength $latex f_c$ times the section area $latex A=Lt$. Must be omitted in all cases, except when the flags &quot;fiberSection&quot;,&nbsp;&quot;fiberSectionShearModel1d&quot;, or &quot;custom&quot; are used&nbsp;</td>
    </tr>
    <tr>
      <td>beta</td>
      <td>Parameter $latex \beta$ as defined <a href="https://wiki.epfl.ch/openseesmasonry/drift-model">here</a>. NOTE: for the moment the model assumes always $latex \beta=0$, ragardless of the imposed value</td>
    </tr>
</table>

<p>
  The axial load ratio/drift capacity relations should be defined for the whole domain [0,1] of the axial load ratio. If incomplete relations are given, a constant drift capacity is assumed for the remaining part of the domain, equal to the closest given value. As an example, a drift model as the one in the figure, fitted on a sample of 35 drift capacities obtained from shear and compression tests on stone masonry walls of irregular/slightly regular typologies (see <a href="https://link.springer.com/article/10.1007%2Fs10518-017-0188-5">Vanin et al., 2017</a> for details), can be imposed as:
</p>

```
-driftShear 0.0 0.015  0.3 0.003  1.0 -driftFlexure  0.0 0.015  0.3 0.003 1.0
```




[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 