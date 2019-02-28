Any section output can be asked with usual syntax (forceAndDeformation, force, deformation, fiber outputs, others). An example of a fibre output that can be asked to any uniaxial material is provided in the following

```
recorder Element -file "fName1" -ele $eTag section $sNum fiber $y $z $mTag stress   
recorder Element -file "fName2" -ele $eTag section $sNum fiber $y $z $mTag strain  
recorder Element -file "fName3" -ele $eTag section $sNum fiber $y $z $mTag tangent 
```

Parameters:

<table>
    <tr>
      <td>fName</td>
      <td>string defining the output name, usually, but not necessarily, in format &ldquo;.out&rdquo;</td>
    </tr>
    <tr>
      <td>eTag</td>
      <td>element to output. Also ranges or multiple elements can be passed to the same recorder</td>
    </tr>
    <tr>
      <td>sNum</td>
      <td>section number. The ordering, starting from 1, is base-element-end section. If omitted, the required output is returned for all sections</td>
    </tr>
    <tr>
      <td>y, z</td>
      <td>local coordinates of the requested fibre</td>
    </tr>
    <tr>
      <td>mTag</td>
      <td>tag of the requested material (in composite sections more than one material can be found at the same location)</td>
    </tr>
</table>

<p>
  &nbsp;
</p>


## Sectional output for NoTensionSection3d

<p>
If the section type is “NoTension3d” (i.e. also in every case in which no section model is directly passed to the element), additionally, the section can record the current value of the state variables controlling the crushing behaviour. The output is requested indifferently as <i>“crushing”</i>, <i>“state”</i>, or <i>“muZeta”</i>. The returned parameters are <em>&#956</em>, or the ductility demand, and <em>&#950</em> representing the ratio between the crushed portion and the length of the section, for both section corners, relative to the <em>i</em>-th slice. In symbols:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/11_sectionRecorders.JPG" height="35" /><\p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/crushing_scheme.jpg" width="650" /><\p>

<p>
If the user is interested to a particular “slice” <em>i</em> in which the section is divided, this can be specified in the recorder; if no slice is specified, as a default option, the central slice is returned. In the first example the state parameters of all three sections, for the central slice, are returned. In the second example, the state parameters of the third section (ordering: sectionI, sectionE, sectionJ), for the fifth slice are returned (slice numbering starts from 1, at the negative side along local axis <em>z</em>)
</p>

```
# only for NoTensionSection3d    
recorder Element -file "fName1" -ele $eTag section   crushing  
recorder Element -file "fName2" -ele $eTag section 3 crushing 5 `
```

<p>
  &nbsp;
</p>


[to shear interface recorders](https://github.com/FrancescoVanin/OpenSees/wiki/Shear-interface-recorders) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 

