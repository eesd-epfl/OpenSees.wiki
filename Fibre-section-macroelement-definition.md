## Fibre section + Gambarotta-Lagomarsino shear model

The sectional response of the macroelement can also be assigned through a generic fibre section model, which needs to be defined before the element declaration. If a standard [Gambarotta-Lagomarsino model](https://github.com/FrancescoVanin/OpenSees/wiki/Gambarotta-Lagomarsino-model) is used for shear, the input string is as follows:

```
-fiberSection  $secI $secE $secJ $h $L $t $E $G $fc $mu $c $Gc $beta
```

  Where:

<table>
    <tr>
      <td>secI</td>
      <td>tag of the section model for the base interface</td>
    </tr>
    <tr>
      <td>secE</td>
      <td>tag of the section model for the element interface</td>
    </tr>
    <tr>
      <td>secJ</td>
      <td>tag of the section model for the end interface</td>
    </tr>
</table>

## Fibre section + uncoupled shear model

<p>
  If, otherwise, the user wants to apply a generic phenomenological law for shear, in combination with a fiber section model for the flexural interfaces, a different input structure can be used. The generic shear model specified here can be any <em><strong>uniaxial</strong></em> material model, whose response will be <strong><em>uncoupled</em></strong> from the axial forces applied to the element.&nbsp;
</p>

```
-fiberSectionShearModel1d  $secI $secE $secJ $shearIP $shearOOP $h 
```

  Where:

<table>
    <tr>
      <td>secI</td>
      <td>tag of the section model for the base interface</td>
    </tr>
    <tr>
      <td>secE</td>
      <td>tag of the section model for the element interface</td>
    </tr>
    <tr>
      <td>secJ</td>
      <td>tag of the section model for the end interface</td>
    </tr>
    <tr>
      <td>shearIP</td>
      <td>tag of the uniaxial material defining the in-plane shear response</td>
    </tr>
    <tr>
      <td>shearOOP</td>
      <td>tag of the uniaxial material defining the out-of-plane shear response</td>
    </tr>
</table>

<p>
As an example of uniaxial material model for the shear response, the <a href="https://github.com/FrancescoVanin/OpenSees/wiki/Ibarra-Medina-Krawinkler-model">Ibarra-Medina-Krawinkler model</a> describes a complex hysteretic response of elements showing limited displacement capacity and strength and stiffness degradation in the post-peak branch and after repeated cycles.
</p>

<p>
  All remaining parameters have the same meaning explained in the <a href="https://github.com/FrancescoVanin/OpenSees/wiki/Tremuri-equivalent-definition">Tremuri-equivalent initialisation</a>.
</p>

<p>
  The automatically assigned weights are the ones of the &ldquo;&ndash;tremuri&rdquo; initialisation (i.e., 0.495<em>h</em> to the end sections and 0.01<em>h</em> to the central section). In order to obtain a correct elastic response they can be <a href="https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags">imposed manually</a> equal to 1/6<em>h</em> and 2/3<em>h</em>, respectively.
</p>

<p>
  &nbsp;
</p>

[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 