The standard use of the element is obtained through the flags “-pier”, “-spandrel”, or “-gable”. The [sectional](https://github.com/FrancescoVanin/OpenSees/wiki/Sectional-response) and [shear models](https://github.com/FrancescoVanin/OpenSees/wiki/Shear-response) are created automatically and do not need to be defined before. For all three, the input structure is:

```
-pier     $h $L $t $E $G $fc $mu $c $Gc $dropDrift $muR   
-spandrel $h $L $t $E $G $fc $mu $c $Gc $dropDrift $muR   
-gable    $h $L $t $E $G $fc $mu $c $Gc $dropDrift $muR
```

Where: 

<table>
    <tr>
      <td>h</td>
      <td>height of the macroelement (dimension in the axis direction, <em>x</em>)</td>
    </tr>
    <tr>
      <td>L</td>
      <td>length of the section (dimension in local direction <em>y</em>)</td>
    </tr>
    <tr>
      <td>t</td>
      <td>thickness of the section (dimension in local direction <em>z</em>)</td>
    </tr>
    <tr>
      <td>E</td>
      <td>Young&rsquo;s modulus of masonry</td>
    </tr>
    <tr>
      <td>G</td>
      <td>Shear modulus of masonry</td>
    </tr>
    <tr>
      <td>fc</td>
      <td>compressive strength</td>
    </tr>
    <tr>
      <td>mu</td>
      <td>friction coefficient defining the peak strength</td>
    </tr>
    <tr>
      <td>c</td>
      <td>cohesion (Mohr-Coulomb force criterion)</td>
    </tr>
    <tr>
      <td>Gc</td>
      <td>parameter defining the pre-peak deformability in shear (see <a href="https://onlinelibrary.wiley.com/doi/abs/10.1002/eqe.2335">Penna et al. (2014)</a>)</td>
    </tr>
    <tr>
      <td>dropDrift</td>
      <td>drift at 20% force capacity loss</td>
    </tr>
    <tr>
      <td>muR</td>
      <td>residual friction coefficient, defining residual capacity and hysteretic behaviour</td>
    </tr>
</table>

For spandrels, as in Tremuri, the height dimension is the horizontal, corresponding always to the dimension in the axis direction. All of these element types can have any orientation; the difference between the three types of elements implemented lays in the type of sectional behaviour that is defined:

* **_pier_**: all three sections are equal, with a nonlinear behaviour; the nonlinear correction term accounting for crushing is applied. Zero tensile strength is applied to all sections, therefore if the element is subjected to traction it can indifferently open in any section (possible convergence/uniqueness of solution issues) 

* **_spandrel_**: the central section of the element is linear elastic, and the two end sections do not include the nonlinear correction term for crushing. An additional elastic contribution, equal to 1e−5 times the initial elastic stiffness, is always added to their response: this correction is meant to always provide a non-zero stiffness to the element, improving convergence and avoiding local collapse of elements for large deformations. If this approach is considered not adequate, or not necessary, spandrels can be modelled also with “pier” type elements without further modifications.

* **_gable_**: equivalent to the “pier” type element in terms of section models. The in-plane dimension of the sections decreases with the height, being equal to L at the base section, 0.5*L at the middle section and to 0.05*L at the end section. The axis direction must point in the direction from the base to the top of the element. If a distributed mass is applied, a suitable [mass distribution](https://github.com/FrancescoVanin/OpenSees/wiki/Mass-matrix) representing a triangular element is considered and the correct self weight can still be applied through an elemental load.


<p>
  &nbsp;
</p>


[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 