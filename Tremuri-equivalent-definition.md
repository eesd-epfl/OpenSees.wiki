An element with an in-plane response equivalent to the one of a Tremuri macrolement can be defined through the flag “-tremuri”. The input structure is:

```
-tremuri   $h $L $t $E $G $fc $mu $c $Gc $beta 
```

Where: 

<table>
    <tr>
      <td>h</td>
      <td>height of the macroelement (dimension in the axis direction, <em>x</em>)</td>
    </tr>
    <tr>
      <td>L</td>
      <td>length of the section (dimension in local direction <em>y</em>)</td>
    </tr>
    <tr>
      <td>t</td>
      <td>thickness of the section (dimension in local direction <em>z</em>)</td>
    </tr>
    <tr>
      <td>E</td>
      <td>Young&rsquo;s modulus of masonry</td>
    </tr>
    <tr>
      <td>G</td>
      <td>Shear modulus of masonry</td>
    </tr>
    <tr>
      <td>fc</td>
      <td>compressive strength</td>
    </tr>
    <tr>
      <td>mu</td>
      <td>friction coefficient defining the peak strength</td>
    </tr>
    <tr>
      <td>c</td>
      <td>cohesion (Mohr-Coulomb force criterion)</td>
    </tr>
    <tr>
      <td>Gc</td>
      <td>parameter defining the pre-peak deformability in shear (see <a href="https://wiki.epfl.ch/openseesmasonry/gambarotta-lagomarsino">Gambarotta-Lagomarsino model</a>)</td>
    </tr>
    <tr>
      <td>beta</td>
      <td>parameter defining the post-peak response (see <a href="https://wiki.epfl.ch/openseesmasonry/gambarotta-lagomarsino">Gambarotta-Lagomarsino model</a>)</td>
    </tr>
</table>

<p>
In order to obtain an equivalent response to Tremuri, the central section is made linear elastic and its integration length is set to 0.01<em>h</em>. The end sections, accounting for all the deformability of the element, are created equal, with a nonlinear behaviour, and feature the nonlinear correction term accounting for crushing. They are assigned an integration length of 0.495<em>h</em> each. This produces an intended elastic stiffness bias, adopted to replicate exactly the in-plane response of the Tremuri element.
</p>

As the tensile strength is zero, the element can give convergence issues, or non-uniqueness of the solution, when subjected to traction: the problem, when relevant, can be masked by the use of a negligible elastic response that never vanishes. Consistently with the “*spandrel*” element instantiation, the flag “*tremuriSpandrel*” can be used to adopt the same approach.

The shear model that is applied is the [Gambarotta-Lagomarsino model](https://github.com/FrancescoVanin/OpenSees/wiki/Gambarotta-Lagomarsino-model) as implemented in Tremuri. The shear area is assumed equal to the entire gross sectional area.

The displacement capacity of the element is defined by the two collapse drifts in flexure and shear failure mode. After the collapse displacement is attained, the lateral capacity of the macrolement is set to zero, while the vertical load-carrying capacity is kept indefinitely. This assumption must be considered when processing the results of a collapse analysis, as experimental evidence shows that also the vertical load-bearing capacity is usually lost short after the loss of lateral force capacity.


<p>
  &nbsp;
</p>


[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 