<p>
  This section shares OpenSees models that make use of the macro-element. In some cases also files for the pre- and post-processing are shared. See example description for details.
</p>

<table>
  <tr>
    <td><img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/sectional_model.JPG" width="400" /></td>
    <td><p><b>Analytical section and fiber section response</b></p>
<a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/MomentCurvature_rotated.tcl">Moment-curvature analysis</a>, for different moment orientations, of a section analytically integrated or a fiber section with the same material model. Model used to produce Figure 5 in Vanin et al. (2019).</td>
  </tr>
  <tr>
 <td><img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/shear_compression_model.jpg" width="400" /></td>
    <td>
<p><strong>Single macro-element subjected to in-plane loading</strong> </p>
      <p>
The model represents cyclic shear-compression tests on masonry walls. The model consists of one macro-element, subjected to a constant axial load and cyclic in-plane lateral displacements.
      </p>
<p> a. <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_flexure.tcl">Cantilever</a>;
      </p>
<p> b. <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_shear.tcl">Double-bending</a>: model used to produce Figures 6 and 7 in Vanin et al. (2019).
      </p>
   </td> 
  </tr>
  <tr>
 <td><img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/oop_examples.JPG" width="400" /></td>
    <td>
<p><strong>	
Single macro-element subjected to static and dynamic out-of-plane loading</strong> </p>
<p> a. Static out-of-plane analyses, with concentrated and distributed loads (<a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_OOP_case1.tcl">case a</a>, <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_OOP_case2.tcl">case b</a>, <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_OOP_case3.tcl">case c</a>, <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_OOP_case4.tcl">case d</a>). The model was used to produce Figure 8 in Vanin et al. (2019);
      </p>
<p> b. <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneElement_OOP_freeVibrations.zip">Dynamic free-vibrations</a> of a cantilever wall with distributed load. The model was used to produce Figures 9 and 10 in Vanin et al. (2019).
      </p>
   </td> 
  </tr>
  <tr>
 <td><img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/One_way_rocking_model.jpg" width="400" /></td>
    <td>
<p><strong>One way rocking</strong> </p>
<p> Model consisting of three macro-elements and zero-length elements modelling the wall-to-wall connection, subjected to <a href="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/examples/OneWayRocking.zip">dynamic free-vibrations</a> from a deformed configuration. Input files and matlab files for postprocessing are provided in the .zip folder.
      </p>
   </td> 
  </tr>
</table>