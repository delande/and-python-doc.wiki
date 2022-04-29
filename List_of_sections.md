Here is a list of the possible sections in a parameter file. The parameters in each section are presented in the [List of parameters](List_of_parameters) page.

* **[System]**

Mandatory section, where the dimension, size, discretisation step, boundary condition... are given. This specifies the geometry of the system, but also information on the disorder-free Hamiltonian.

* **[Disorder]**

Mandatory section, where the disorder properties (type, correlation function, correlation length...) are characterized. 

* **[Averaging]**

Mandatory section, where the number of independent disorder configurations is given. The results are averaged over these disorder configurations.

* **[Spin]**

Optional section, needed when you want to add a spin degree of freedom. Presently, only spin-1/2 in dimension 1 with uniform spin-orbit interaction is supported. 

* **[Nonlinearity]**

Optional section, needed when you want to solve the Gross-Pitaevskii equaion (otherwise, it solves the Schroedinger equation). 
Meaningful only for temporal propagation and spectral function.

* **[Wavefunction]**

Optional section, but mandatory for temporal propagation and spectral function. It is where the initial wavefunction is described.

* **[Propagation]**

 

 