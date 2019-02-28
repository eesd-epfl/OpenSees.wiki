The flexural behaviour of the macroelement is defined by the three sectional deformation models applied at the two extremities and in the middle of the element. These sectional models can be either analytically solved or numerically integrated.

For the first approach there is no need of defining a sectional response model before the definition of the macroelement, and this part can therefore be [skipped](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition).

The sectional model does not describe the response in terms of sectional displacements but in terms of sectional deformations. Finite rotations and axial displacements are retrieved from the sectional deformations through integration along an integration length, optionally specified when declaring the macroelement. Therefore, the stiffness values passed to the sectional model are always, directly, the masonry material properties.

If the sectional model is numerically integrated, a fibre section must be defined and passed to the element. The standard commands in OpenSees for the definition of a [uniaxial material](http://opensees.berkeley.edu/wiki/index.php/UniaxialMaterial_Command) model, and a [fibre section](http://opensees.berkeley.edu/wiki/index.php/Fiber_Section), can be used. Any uniaxial material model can be used, being particularly interesting for the modelling of masonry the use of concrete models (Concrete01, Concrete02, ..) capable of capturing the main features of its uniaxial cyclic response.

The modelling of spandrels could require the use of a material model including a tensile strength contribution, deriving from friction along bed-joints, depending on the compression stress acting on the node and the interlocking of the masonry texture. One approximation can be obtained through the use of a material model featuring a constant tensile strength and a certain postpeak strength degradation. The user should consider in this case that the postpeak behaviour would be very fragile if the failure mechanism involves the tensile cracking of the units, while it features negligible strength degradation if failure is reached for sliding along bed-joints.


## Tremuri material model

The material model postulated in Tremuri has zero tensile strength and a damage behaviour in compression, with limited compressive strength and no strength degradation. A new material model, loaded from the external library CompressionDamage1d.dll, fully equivalent to the one postulated in the Tremuri sectional model, can be defined as:

```
uniaxialMaterial CompressionDamage1d   $uniMatTag   $E   $fc
```
<p>
  Parameters:
</p>

<table>
    <tr>
      <td>uniMatTag</td>
      <td>tag of the uniaxial material (integer)</td>
    </tr>
    <tr>
      <td>E</td>
      <td>Young’s modulus of masonry</td>
    </tr>
    <tr>
      <td>fc</td>
      <td>compressive strength (positive value)</td>
    </tr>
</table>

Any set of consistent units can be used. A rectangular patch of fibres can be defined through:

```
section Fiber $tagSection -GJ $GJ {
     patch rect $matTag $nFibersIP $nFibersOOP \
     [expr -$L/2.] [expr -$t/2.] [expr $L/2.] [expr $t/2.]  }
```
<p>
  Where:
</p>

<table>
    <tr>
      <td>tagSection</td>
      <td>tag of the sectional model</td>
    </tr>
    <tr>
      <td>matTag</td>
      <td>tag of the uniaxial material assigned to the patch of fibres</td>
    </tr>
    <tr>
      <td>GJ</td>
      <td>Torsional stiffness of the section (optional)</td>
    </tr>
    <tr>
      <td>nFibersIP</td>
      <td>number of fibres in the in-plane direction (<em>y</em> local axis)</td>
    </tr>
    <tr>
      <td>nFibersOOP</td>
      <td>number of fibres in the out-of-plane direction (<em>z</em> local axis)</td>
    </tr>
    <tr>
      <td>L</td>
      <td>length of the section (dimension in local direction <em>y</em>)</td>
    </tr>
    <tr>
      <td>t</td>
      <td>thickness of the section (dimension in local direction <em>z</em>)</td>
    </tr>
</table>

Any other fibre section type defined in OpenSees can be used (circular, polygonal, etc.) and it can be equipped with single reinforcement fibres for modelling reinforced masonry or elements retrofitted through application of FRP layers or lime/concrete jacketing.

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/compressive.jpg" width="300" /> <\p>


## Tremuri section model

The analytically-solved [sectional model](https://github.com/FrancescoVanin/OpenSees/wiki/Sectional-response), equivalent to the model implemented in Tremuri, in terms of in-plane response, can be used without the explicit definition of a tagged sectional model. If, for other reasons, a section model of this kind has to be defined, the input format is as follows (being it a section ForceDeformation model it cannot be provided through a library - download a 64bit OpenSees binary [here](https://github.com/FrancescoVanin/OpenSees/blob/master/Win64/bin/OpenSees.exe) compiled for Windows or build your own).

```
section NoTensionSection3d $secTag $E $G $L $t $J $fc $numSlices
```
<p>
  Where:
</p>

<table>
    <tr>
      <td>secTag</td>
      <td>tag of the sectional model</td>
    </tr>
    <tr>
      <td>E</td>
      <td>elastic modulus of masonry</td>
    </tr>
    <tr>
      <td>G</td>
      <td>shear modulus (used only for the torsional response)</td>
    </tr>
    <tr>
      <td>t</td>
      <td>thickness of the section (dimension in local direction <em>z</em>)</td>
    </tr>
    <tr>
      <td>L</td>
      <td>length of the section (dimension in local direction <em>y</em>)</td>
    </tr>
    <tr>
      <td>J</td>
      <td>torsional modulus of the section (input -1 to use the torsional modulus of a rectangular section)</td>
    </tr>
    <tr>
      <td>fc</td>
      <td>compressive strength</td>
    </tr>
    <tr>
      <td>numSlices</td>
      <td>number of slices considered to calculate the crushing correction, optional (default: 5)</td>
    </tr>
</table>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/crushing_scheme.jpg" width="650" /> <\p>




[to element definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
