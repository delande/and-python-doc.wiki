The _anderson_ module is essentially a collection of the various classes. Each class is defined in a separate python file, together with its methods. 

The _anderson_ module contains a single method _determine_if_launched_by_mpi_ which determines if the script was launched within MPI, see [MPI](MPI) for details.

The classes are:
* [Geometry](Geometry). This defines the geometry of the system.
* [Hamiltonian](Hamiltonian). This is a daugther class of Geometry where the properties of the hamiltonian are set.
* [Wavefunction](Wavefunction). This is a daugther class of Geometry where the properties of the wavefunction are set.
* [Propagation](Propagation). Class for temporal propagation.
* [Measurement](Measureemnt). This is a daughter class of Geometry where measurements of various quantities are performed.
* [Lyapounov](Lyapounov). This is not a class yet, just a collection of routines to compute the localization length.
* [Diag](Diag). This class contains the various methods for computing the energy spectrum and related quantities.
* [I/O](I/O). This is not a class yet, just a collection of routines for parsing parameters and printing results.
* [Timing](Timing). This is the class which monitors the CPU time and number of operations performed by the code.

