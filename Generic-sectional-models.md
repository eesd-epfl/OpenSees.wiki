<p>
  The user can also adapt freely the section and shear interface models to apply to the macroelement specifying them before its declaration. The sectional model represents the moment-curvature response. The shear model accounts for the shear deformations of the whole panel and is defined in terms of force-lumped displacement. The input string that follows the flag &ldquo;-custom&rdquo; has the format:
</p>

```
-custom  $secI $secE $secJ $shearIP $shearOOP $h $E 
```

<p>
  Where:
</p>

<table>
    <tr>
      <td>secI</td>
      <td>tag of the <a href="http://opensees.berkeley.edu/wiki/index.php/Section_Command">section model</a> for the base interface</td>
    </tr>
    <tr>
      <td>secE</td>
      <td>tag of the <a href="http://opensees.berkeley.edu/wiki/index.php/Section_Command">section model</a> for the element interface</td>
    </tr>
    <tr>
      <td>secJ</td>
      <td>tag of the <a href="http://opensees.berkeley.edu/wiki/index.php/Section_Command">section model</a> for the end interface</td>
    </tr>
    <tr>
      <td>shearIP</td>
      <td>tag of the shear model for in-plane response (<a href="http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command">nDMaterial</a>)</td>
    </tr>
    <tr>
      <td>shearOOP</td>
      <td>tag of the shear model for out-of-plane response (<a href="http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command">nDMaterial</a>)</td>
    </tr>
    <tr>
      <td>h</td>
      <td>height of the macroelement (dimension in the axis direction, x)</td>
    </tr>
    <tr>
      <td>E</td>
      <td>Young&rsquo;s modulus of masonry</td>
    </tr>
</table>


<p>
  The shear models to be defined are <a href="http://opensees.berkeley.edu/wiki/index.php/NDMaterial_Command">nDMaterial</a>&nbsp;models. The first direction is the axial response, and can be equipped with any penalty stiffness (suggested: axial stiffness of the element). The second direction is the shear response, that should be equipped with the element shear stiffness. Other directions than the first two are not considered.
</p>

<p>
  It is important to note that the element postulates a zero-dilatancy when imposing the equilibrium between the sectional response and the shear spring at mid-height. The material model, therefore, must respect this hypothesis, otherwise the equilibrium condition would not be enforced.
</p>

<p>
  &nbsp;
</p>

[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 