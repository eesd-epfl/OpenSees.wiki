<p>
  The outputs that the element can give are defined through <a href="http://opensees.berkeley.edu/wiki/index.php/Element_Recorder">element recorders</a>, as for all other element types in OpenSees. The standard element recorders that can be asked are:
</p>

* **_"force”_**: resisting forces in global coordinates (alternatively, “globalForce”, “forces”). The ordering of the 18 outputs is: forces at node I, forces at node J, internal forces (node E). All forces are expressed in the global coordinate system. In symbolic notation:

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/10_globalForces.JPG" width="350" /><\p>


* **_"basicForces”_**: basic (interface) forces. The ordering of the 12 outputs is: axial force and moments at the first section, including torsional response, axial force and moments at the second and third section, shear interface responses. All forces are expressed in local coordinate system. In symbolic notation:

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/10_localForces.JPG" width="550" /><\p>

* **_“drift”_**: two-element vector containing the current element drifts respectively, in shear and flexure. Does not correspond exactly to the recorder in Tremuri, as this gives the current value and the maximum value reached in the loading history. The latter output in OpenSees can be asked through an [“EnvelopeElement” recorder](http://opensees.berkeley.edu/wiki/index.php/ElementEnvelopeRecorder) or obtained in post-processing.


<p>
  &nbsp;
</p>

```
# element output 
recorder Element  -file "fName1" -time -ele $eTag force   
recorder Element  -file "fName2" -time -ele $eTag forceLocal  
recorder Element  -file "fName3" -time -ele $eTag drift  
```


<p>
  &nbsp;
</p>


[to section recorders](https://github.com/FrancescoVanin/OpenSees/wiki/Material-section-definition) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
