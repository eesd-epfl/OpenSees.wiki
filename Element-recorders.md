<p>
  The outputs that the element can give are defined through <a href="http://opensees.berkeley.edu/wiki/index.php/Element_Recorder">element recorders</a>, as for all other element types in OpenSees. The standard element recorders that can be asked are:
</p>

* **_"force”_**: resisting forces in global coordinates (alternatively, “globalForce”, “forces”). The ordering of the 18 outputs is: forces at node I, forces at node J, internal forces (node E). All forces are expressed in the global coordinate system. In symbolic notation:



<p>
  $latex q_{global}=[\begin{matrix} F_{XI},&nbsp;F_{YI},&nbsp;F_{ZI}, M_{XI}, M_{YI}, M_{ZI},&nbsp; ... \\ F_{XJ},&nbsp;F_{YJ},&nbsp;F_{ZJ}, M_{XJ}, M_{YJ}, M_{ZJ}, ...&nbsp; \\&nbsp;F_{XEA},&nbsp;F_{YEA},&nbsp;F_{ZEA}, F_{XEB}, F_{YEB}, F_{ZEB}] \end{matrix}$
</p>

<p>
  &nbsp;
</p>

<ul>
  <li>&ldquo;<em><strong>drift</strong></em>&rdquo;: two-element vector containing the current element drifts respectively, in shear and flexure. Does not correspond exactly to the recorder in Tremuri, as this gives the current value and the maximum value reached in the loading history. The latter output in OpenSees can be asked through an &ldquo;<a href="http://opensees.berkeley.edu/wiki/index.php/ElementEnvelopeRecorder">EnvelopeElement&rdquo; recorder</a> or obtained in post-processing.</li>
</ul>

<p>
  &nbsp;
</p>

<p>
  &nbsp;
</p>

<div style="background:#eee; border:1px solid #ccc; padding:5px 10px">
  <span style="font-size:12px"><span style="font-family:courier new,courier,monospace"><span class="marker"><span style="color:#008000"># element output</span><span style="color:#FF8C00">&nbsp;</span><br />
  recorder Element&nbsp; <span style="color:#B22222">-file</span> <strong>&quot;fName1&quot;</strong> <span style="color:#B22222">-time -ele</span> <span style="color:#808080">$eTag</span> force&nbsp;&nbsp;<span style="color:#FF8C00">&nbsp;</span><br />
  recorder Element&nbsp; <span style="color:#B22222">-file</span> <strong>&quot;fName2&quot;</strong> <span style="color:#B22222">-time -ele</span> <span style="color:#808080">$eTag</span> forceLocal<span style="color:#808080">&nbsp;&nbsp;</span><br />
  recorder Element&nbsp; <span style="color:#B22222">-file</span> <strong>&quot;fName3&quot;</strong> <span style="color:#B22222">-time -ele</span> <span style="color:#808080">$eTag</span> drift<span style="color:#808080">&nbsp;&nbsp;</span> </span></span></span>
</div>

<p>
  &nbsp;
</p>

<p>
  &nbsp;
</p>

<p>
  <strong><a href="https://wiki.epfl.ch/openseesmasonry/sectional-recorders">to section recorders</a>&nbsp; &nbsp;/&nbsp; &nbsp;<a href="https://wiki.epfl.ch/openseesmasonry">home</a></strong>&nbsp;
</p>


[back to macroelement definition](https://github.com/FrancescoVanin/OpenSees/wiki/Macroelement-definition) / [to flags definition](https://github.com/FrancescoVanin/OpenSees/wiki/Additional-flags) / [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
