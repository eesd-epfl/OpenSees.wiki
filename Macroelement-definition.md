The macroelement implementation is defined in the library Macroelement3d.dll ([download binary](https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/x64/Release/Macroelement3d.dll) or [build the library](https://github.com/FrancescoVanin/OpenSees/tree/master/DEVELOPER/element/cpp/Macroelement3d/Macroelement3d)). Different input structures are available to make the definition more straightforward for the use of the macroelement in different contexts. The first part of the input string, defining the geometry, is common to all input formats:

```
element Macroelement3d $eTag $nI $nJ $nE $aX $aY $aZ $oopX $oopY $oopZ <-flags>
```

Where: 

<table>
    <tr>
      <td>eTag</td>
      <td>element tag</td>
    </tr>
    <tr>
      <td>nI</td>
      <td>first node of the element</td>
    </tr>
    <tr>
      <td>nJ</td>
      <td>end node of the element</td>
    </tr>
    <tr>
      <td>nE</td>
      <td>element node, containing the internal degrees of freedom, defining the barycentre of the element</td>
    </tr>
    <tr>
      <td>aX, aY, aZ</td>
      <td>direction vector of the axis of the element. Indicates points from I to J, not vice-versa.</td>
    </tr>
    <tr>
      <td>oopX, oopY, oopZ</td>
      <td>direction vector of the out-of-plane direction</td>
    </tr>
    <tr>
      <td>flags</td>
      <td>different input structures available (described in the following)</td>
    </tr>
</table>


The geometry and spatial orientation of the element is fully described by these inputs. Node E defines the barycentre of the element. The position of the end interfaces is calculated considering the orientation of the axis of the element and its length (defined in the second part of the input). Nodes I and J can be located in any position; if their location differs from the element ends, a rigid offset is defined.

The orientation of the section is defined by the out-of-plane vector. The in-plane vector is calculated as the one perpendicular to the plane defined by the vectors axis and oop, and the oop re-computed as the vector perpendicular to the plane defined by the in-plane vector and the axis. In such way, an orthonormal set of orientation axes is always defined, avoiding problems if the two input vectors axis and oop are not exactly perpendicular.

The sectional properties can be assigned following different input structures:

* [Standard definition](https://github.com/FrancescoVanin/OpenSees/wiki/Standard-element-definition)
* [Tremuri-equivalent definition](https://github.com/FrancescoVanin/OpenSees/wiki/Tremuri-equivalent-definition)
* [Generic fibre section](https://github.com/FrancescoVanin/OpenSees/wiki/Fibre-section-macroelement-definition)
* [Generic sectional models](https://github.com/FrancescoVanin/OpenSees/wiki/Generic-sectional-models)

Additional flags can be added to specify further options:

* [Drift models for loss of lateral load and axial force capacity](https://github.com/FrancescoVanin/OpenSees/wiki/Drift-capacity-model-definition)
* [Additional flags](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags)

<p>
  &nbsp;
</p>
<p>
  &nbsp;
</p>


[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
