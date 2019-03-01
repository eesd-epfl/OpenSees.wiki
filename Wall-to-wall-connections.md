Wall-to-wall connections can be modelled as rigid connections if the user is not interested in capturing the possible failure of the connection for the opening of a vertical crack between two walls. In this case a contraint of the type "equalDOF" can be appied between the nodes of the two façades, or simply the same node, with adequate offsets, can be connected to the elements of different façades.

On the other hand, if the user wants to capture a possible failure of wall-to-wall connections, they can be modelled through [zero-length elements](https://github.com/FrancescoVanin/OpenSees/wiki/Zero-length-elements-definition) to which a proper uniaxial material model is attached.  Any uniaxial material featuring a finite, non-zero tensile strength and proper crack-closure description is suitable, for example [Concrete02](http://opensees.berkeley.edu/wiki/index.php/Concrete02_Material_--_Linear_Tension_Softening).


<p>
  &nbsp;
</p>

[home](https://github.com/FrancescoVanin/OpenSees/wiki/Home)
