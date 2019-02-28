The shear model implemented in the macroelement in [Penna et al. (2014)](https://onlinelibrary.wiley.com/doi/full/10.1002/eqe.2335), deriving from an integration along the section of the interface model proposed in [Gambarotta & Lagomarsino (1988)](https://onlinelibrary.wiley.com/doi/10.1002/%28SICI%291096-9845%28199704%2926%3A4%3C423%3A%3AAID-EQE650%3E3.0.CO%3B2-%23), is implemenrted here without further modifications. Details on the implementation are given in the two references. Additionally, the consistent algorthmic tangent matrix was derived and implemented, to ensure quadratic convergence when implicit methods are applied. 

The maximum shear capacity of the Gambarotta Lagomarsino is defined by a Mohr-Coulomb criterion (with N in compression), applied on the gross section, as:

