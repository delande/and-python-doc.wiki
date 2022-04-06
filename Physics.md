In this section, I discuss physics, leaving numerical methods and implementation
details for other sections.



### What is it?
The and-python is a project written mainly in Python for numerical simulations
of disordered quantum systems, oriented towards transport properties
such as Anderson localization.
It provides different methods for solving the Schroedinger equation - either
time-independent or time-dependent - or the time-dependent Gross-Pitaevskii
equation. This allows to compute the Green function, and to deduce
from it different quantities such as eigenergies/eigenstates, density of states,
spectral function, total transmission across a sample, 
giving access to the localization length for the non-interacting (Schroedinger) 
system. It is aimed at computing quantities averaged over disorder realizations,
although it can also provide the statistical distributions of some quantities.
The present version should work in arbitrary dimension, although it has been tested only in dimensions 1, 2 and 3.

**IMPORTANT**: This project is for a one-body wave equation. It may be used for many-body physics in the mean-field approximation (Gross-Pitaevskii equation) but **NOT** for general many-body dynamics.
 
### How does it work?
The starting point is the time-dependent Schroedinger equation for a massive particle in a disordered potential:

![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=i\frac{d|\psi(t)\rangle}{dt}\%20=\%20\%20\%20\%20\%20\%20\%20\%20\%20H|\psi(t)\rangle

![formula](https://render.githubusercontent.com/render/math?math=i\frac{d|\psi(t)\rangle}{dt}=H|\psi(t)\rangle)

where the Hamiltonian is given by:

![f2]

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=H={\frac{\bf{p}^2}{2m}}+V(\bf{r})

<img src="(https://render.githubusercontent.com/render/math?math=H-V(r))">

<img src="https://render.githubusercontent.com/render/math?math={\color{white}\L = -\sum_{j}[T_{j}ln(O_{j})] + \frac{\lambda W_{ij}^{2}}{2} \rightarrow \text{one-hot} \rightarrow -ln(O_{c}) + \frac{\lambda W_{ij}^{2}}{2}}">

<img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">

The Schroedinger or Gross-Pitaevskii is discretized on a regular grid in
configuration space. The kinetic energy (Laplace operator) is discretized 
with a 3-point (in 1D) approximation, altough higher degree approximations 
could be easily added.  
The resulting discretized Hamiltonian is a sparse matrix (tridiagonal in 1D),
which can be efficiently manipulated.
For the Gross-Pitaevskii, the additional nonlinear term is purely diagonal.
The choice of units is hbar=1 and, by default m=1, although the latter value can be modified using the parameter one_over_mass.

Note that it is possible to add an additional degree of freedom on each site, typically a spin. The local Hilbert space on each site must be identical. At the moment, it has been tested only in dimension 1 with a spin-orbit interaction.

### Possible calculations

[Exact diagonalization](Exact_diagonalization)

[Localization length](Localization_length)

[Temoporal propagation](Temporal_propagation)

[Spectral function](Spectral_function)

[Density of states](Density_of_states)
