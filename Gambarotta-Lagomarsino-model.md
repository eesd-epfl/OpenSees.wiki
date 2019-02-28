The shear model implemented in the macroelement in [Penna et al. (2014)](https://onlinelibrary.wiley.com/doi/full/10.1002/eqe.2335), deriving from an integration along the section of the interface model proposed in [Gambarotta & Lagomarsino (1988)](https://onlinelibrary.wiley.com/doi/10.1002/%28SICI%291096-9845%28199704%2926%3A4%3C423%3A%3AAID-EQE650%3E3.0.CO%3B2-%23), is implemenrted here without further modifications. Details on the implementation are given in the two references. Additionally, the consistent algorthmic tangent matrix was derived and implemented, to ensure quadratic convergence when implicit methods are applied. 

<p>
The maximum shear capacity of the Gambarotta Lagomarsino is defined by a Mohr-Coulomb criterion (with <em>N</em> positive in compression), applied on the gross section, as:
</p>

<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/eqs/06_GL_forceCapacity.JPG" height="30" /><\p>

<p>
Nonlinearity of the response begins when the frictional capacity is exceeded. The cohesive contribution undergoes progressive damage, controlled by a damage variable <em>&#945</em>; (which can be exported). The maximum force capacity is reached for <em>&#945</em>=1, and for a displacement smax controlled by a material parameter <em>G<sub>c</sub></em>. The postpeak response, in which the cohesive contribution is progressively lost, is controlled by a second parameter <em>&#946</em>. The shape of hysteretic cycles, and therefore the dissipation described by the model, depends by the proportion between the cohesive and the frictional contribution. As for all shear models, complete or partial loss of the lateral load bearing capacity can be controlled by the drift criterion attached to the element.
</p>


<p align="center"> <img src="https://github.com/FrancescoVanin/OpenSees/blob/master/DEVELOPER/element/cpp/Macroelement3d/wiki/images/gambarotta.JPG" width="650" /><\p>


<p>
  &nbsp;
</p>

[back to standard element definition](https://github.com/FrancescoVanin/OpenSees/wiki/Standard-element-definition)    /     [home](https://github.com/FrancescoVanin/OpenSees/wiki/Home) 
