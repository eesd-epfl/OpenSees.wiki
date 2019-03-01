If zeroLengthND elements are used for modelling floor-to-wall connections, a simple material model for frictional interfaces is defined in the library BeamFrictionSupport.dll.

<p>
  The local direction <em>x</em> of this material defines the direction in which the vertical load is acting. In the perpendicular plane frictional sliding is allowed, ruled by a friction coefficient <em>mu</em> (no cohesion is modelled). The material can fail, losing also load-bearing capacity if the sliding in positive direction <em>y</em> (beam direction) a maximum slip is exceeded. Also, the material can model pounding of the beam when the slip in negative direction <em>y</em> or any direction <em>z</em> exceeds a &ldquo;gap&rdquo; value that can be imposed.
</p>

 The input structure is:

```
nDMaterial BeamFrictionSupport  $matTag $E $G $mu <-anchoring $dx> <-gap $gapY $gapZ>
```

Where:

<table>
    <tr>
      <td>matTag</td>
      <td>material tag</td>
    </tr>
    <tr>
      <td>E, G</td>
      <td>penalty stiffnesses of the interface in <em>x</em> and <em>y-z</em> directions, respectively</td>
    </tr>
    <tr>
      <td>dx</td>
      <td>(optional) maximum slip in positive <em>y</em> direction before contact is lost (default: infinite)</td>
    </tr>
    <tr>
      <td>gapY, gapZ</td>
      <td>(optional) maximum slip in negative <em>y</em> or <em>z</em> direction before pounding occurs and the stiffness is restored (default: infinite)</td>
    </tr>
</table>


<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/slip_scheme.jpg" width="350" /> <\p>


<p>
  &nbsp;
</p>

[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home)