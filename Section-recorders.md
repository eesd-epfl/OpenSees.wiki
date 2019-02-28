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


## Sectional output for NoTensionSection3d

<p>
If the section type is “NoTension3d” (i.e. also in every case in which no section model is directly passed to the element), additionally, the section can record the current value of the state variables controlling the crushing behaviour. The output is requested indifferently as <i>“crushing”</i>, <i>“state”</i>, or <i>“muZeta”</i>. The returned parameters are <em>&#956</em>, or the ductility demand, and <em>&#950</em> representing the ratio between the crushed portion and the length of the section, for both section corners, relative to the <em>i</em>-th slice. In symbols:
</p>


<p>
  &nbsp;
</p>


[to section recorders](https://github.com/FrancescoVanin/OpenSees/wiki/Material-section-definition) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 

