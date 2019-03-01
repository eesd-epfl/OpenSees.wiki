Wall-to-wall connections can be modelled as rigid connections if the user is not interested in capturing the possible failure of the connection for the opening of a vertical crack between two walls. In this case a contraint of the type "equalDOF" can be appied between the nodes of the two façades, or simply the same node, with adequate offsets, can be connected to the elements of different façades.

On the other hand, if the user wants to capture a possible failure of wall-to-wall connections, they can be modelled through [zero-length elements](https://github.com/FrancescoVanin/OpenSees/wiki/Zero-length-elements-definition) to which a proper uniaxial material model is attached.  Any uniaxial material featuring a finite, non-zero tensile strength and proper crack-closure description is suitable, for example [Concrete02](http://opensees.berkeley.edu/wiki/index.php/Concrete02_Material_--_Linear_Tension_Softening).


Alternatively, a very simple one, developed for the use in a wall-to-wall interface, is provided in the library TensionDamage1d ([download binary](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/material/cpp/TensionDamage1d/x64/Release/TensionDamage1d.dll) 64bit for Windows or [build your own](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/material/cpp/TensionDamage1d/TensionDamage1d)). The material features a linear elastic behaviour in compression, with no crushing, and a finite tensile strength with exponential softening. The syntax is:

```
uniaxialMaterial TensionDamage1d  $matTag  $k  $Ft  $GfI
```

Where:

<table>
    <tr>
      <td>matTag</td>
      <td>material tag</td>
    </tr>
    <tr>
      <td>k</td>
      <td>stiffness of the interface</td>
    </tr>
    <tr>
      <td>Ft</td>
      <td>tensile (force) capacity of the interface</td>
    </tr>
    <tr>
      <td>GfI</td>
      <td>area under the force-displacement curve (fracture energy in mode I multiplied by the tributary area)</td>
    </tr>
</table>

The material can however describe also a stress-strain relation, where the parameters would represent material stiffness, tensile strength and fracture energy divided by the integration length. As for application in a zero-length interface the material model must be formulated in terms of force-displacement; the (penalty) stiffness and the force capacity can be obtained integrating the properties of the material along a certain area attributed to the zero-length interface.

<p>
  &nbsp;
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/opening_scheme.jpg" width="350" /> <\p>


<p>
  &nbsp;
</p>

[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home)
