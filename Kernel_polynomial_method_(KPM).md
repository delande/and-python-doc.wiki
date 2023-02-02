The Kernel Polynomial Method (KPM in the following) is a numerical method used in the _and-python_ package to compute the spectral function, the  density of states and the temporal evolution of an arbitrary initial state. In a forthcoming version, it will also be used for fitering in energy an arbitrary state. 

Useful references are:
* [WWAF] A. Weisse, G., Wellein, A. Alvermann and H. Fehske [Rev. Mod. Phys. 78, 275 (2006)](https://link.aps.org/doi/10.1103/RevModPhys.78.275).
* [HWMSD] A. Holzner, A. Weischselbaum, I. P. McCulloch, U. Schollwoeck and J. von Delft [Phys. Rev. B 83, 195115 (2011)](https://link.aps.org/doi/10.1103/PhysRevB.83.195115).
* [HKM] J.C. Halimeh, F. Kolley and I. P. McCulloch  [Phys. Rev. B 92, 115130 (2015)](https://link.aps.org/doi/10.1103/PhysRevB.92.115130).
* [WF] A. Weisse and H. Fehske [Lect. Notes Phys. 739, 545 (2008)](https://link.springer.com/chapter/10.1007/978-3-540-74686-7_19).
* [SG] S. Ghosh, _Momentum signatures of the Anderson transition_, [PhD thesis, NUS Singapore and UPMC Paris (France), 1997](https://scholarbank.nus.edu.sg/handle/10635/137758).
* [RM] S. Roche and D. Mayou, [Phys. Rev. Lett. 79, 2518 (1997)](https://link.aps.org/doi/10.1103/PhysRevLett.79.2518).

[WAAF] is a good general reference on KPM. A slightly more detailed version is [WF]. It mainly concentrate on density of states and spectral funnctions.

For temporal evolution, see [RM], [HWMSD] and [HKM].

The thesis of Sanjib Ghosh [SG] contains relevant details on the implementation of the KPM method, also for energy filtering. Although Sanjib used a different software (a pure-C program with a slightly different implementation), most of what is written in [SG] is relevant for the _and-python_ package.
 

***

The description which follows is essentially based on [WWAF], with contributions of [HWMSD], [HKM] and [SG] for the temporal propagation.

# Basics of the KPM method
The starting point is that we want to compute the expectation value of an operator which depends on a disordered Hamiltonian H. The operator can be Tr(\delta(H-E)) if one wants to compute a density of states, a diagonal element of of \delta(H-E) for a spectral function, or \exp(-iHt) for the evolution operator. 
  