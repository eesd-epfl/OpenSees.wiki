The definition of an equivalent frame model through this macroelement requires in particular the explicit modelling of wall-to-wall connections and floor-to-wall connections, as well as the floor behaviour.

Wall-to-wall and wall-to-floor connections can be modelled by zero-length elements. If the response in different directions is not coupled, as for wall-to-wall connections, standard [zero-length elements](http://opensees.berkeley.edu/wiki/index.php/ZeroLength_Element) can be used:

```
# standard zero length element with no coupling (one line)    
element zeroLength  $eTag  $nI  $nJ   -mat $mat1 $mat2 ...    -dir $dir1 $dir2 ...     -orient $x1 $x2 $x3 $y1 $y2 $y3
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
      <td>second node of the element</td>
    </tr>
    <tr>
      <td>mat1, mat2</td>
      <td>list of uniaxial material models to apply to the different directions</td>
    </tr>
    <tr>
      <td>dir1, dir2</td>
      <td>list of directions to which the material models are applied</td>
    </tr>
    <tr>
      <td>x1, x2, x3</td>
      <td>direction vector of the local <em>x</em> axis</td>
    </tr>
    <tr>
      <td>y1, y2, y3</td>
      <td>vector laying in the local <em>xy</em> plane</td>
    </tr>
</table>

<p>
  If there is the need of considering the coupling of the material response in different directions (for example for frictional models) <a href="http://opensees.berkeley.edu/wiki/index.php/ZeroLengthND_Element">ZeroLengthND</a>&nbsp;elements can be used, to which a nDMaterial can be attached:
</p>

```
# ND zero length element with coupling (one line)    
element zeroLengthND $eTag $nI $nJ $matND -orient $x1 $x2 $x3 $y1 $y2 $y3
```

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
      <td>second node of the element</td>
    </tr>
    <tr>
      <td>matND</td>
      <td>ND material model to be applied</td>
    </tr>
    <tr>
      <td>x1, x2, x3</td>
      <td>direction vector of the local <em>x</em> axis</td>
    </tr>
    <tr>
      <td>y1, y2, y3</td>
      <td>vector laying in the local <em>xy</em> plane</td>
    </tr>
</table>

If the orientation is not specified the local axis have the same orientation as global axes. To define the orientation of the interface in the right sense, one must consider that a displacement in the (positive) x local direction of node J, keeping node I in its position, has to correspond to an opening of the interface.


## Rigid links
<p>
  Since zero-length element need to be defined between nodes that are truly in the same location, often there is the need of duplicating nodes in the same location (for floor-to-wall interfaces) or creating new nodes connected to their master node by a <a href="http://opensees.berkeley.edu/wiki/index.php/RigidLink_command">rigid link</a>. The latter procedure does not increase the number of degrees of freedom of the problem to solve, as the degrees of freedom of the new node are considered linearly dependent on the degrees of freedom of the master node and do not constitute additional variables to solve for.
</p>

To exploit this advantage, the rigid link must not be created using a stiff beam element, but a rigid link can be imposed between the master and the slave node as a constraint, with the following syntax.

```
rigidLink beam $masterNode $slaveNode
constraints Transformation
```

<p>
The <a href="http://opensees.berkeley.edu/wiki/index.php/Constraints_Command">constraint handler</a>, to be specified just once at the moment of initialisation of the system, has to be of the kind &ldquo;Transformation&rdquo; to be able to handle linear relations between degrees of freedom expressed in matrix form, such as the ones of a rigid beam. It is important to remind that the internal node of the macroelement is equipped with two sets of translational degrees of freedom, therefore it is not suitable to be used in combination with rigid links of beam type (but can be connected through <a href="http://opensees.berkeley.edu/wiki/index.php/EqualDOF_command">equalDOF links</a>, if this makes sense).
</p>


<p>
  &nbsp;
</p>

[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home)


