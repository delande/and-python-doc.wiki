In this section, I discuss physics, leaving numerical methods and implementation
details for other sections.

# What is it?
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
 
# How does it work?
The Schroedinger or Gross-Pitaevskii is discretized on a regular grid in
configuration space. The kinetic energy (Laplace operator) is discretized 
with a 3-point (in 1D) approximation, altough higher degree approximations 
could be easily added.  
The resulting discretized Hamiltonian is a sparse matrix (tridiagonal in 1D),
which can be efficiently manipulated.
For the Gross-Pitaevskii, the additional nonlinear term is purely diagonal.
The choice of units is hbar=1 and, by default m=1, although the latter value can be modified using the parameter one_over_mass.

Note that it is possible to add an additional degree of freedom on each site, typically a spin. The local Hilbert space on each site must be identical. At the moment, it has been tested only in dimension 1 with a spin-orbit interaction.

# How to get it on your computer?
The code is hosted on Github, on the repository _and-python_ owned by _delande_. It is a private repository, which can be used only by selected users. If you want to have access, please send an email to Dominique.Delande@lkb.upmc.fr. If your access is granted, you will receive a pair of private and public SSH keys, which you have to put in the _.ssh_ sub-directory in your home-directory (this is for Linux, should work also for MacOS, no support at all for M$Window$). In yout _.ssh._ sub-directory, you should have the following two files with the proper rights:
<pre>
 -rw-------  id_rsa_github
 -rw-r--r--  id_rsa_github.pub
</pre>
Note that the private key should be readable only by you (hence no `-rw-r--r--` right, only `-rw-------`).

You should also add in your _.ssh/config_ file the following lines:
<pre>
Host github-and-python github.com
  Hostname github.com
  IdentityFile /users/jussieu/toto/.ssh/id_rsa_github
</pre>
for user _toto_ at LKB Jussieu (customize for your own homedir).  

In order to clone (=copy) the current version of _and-python_ on your computer, go to the proper directory where you want to install and type:

`git clone git@github-and-python:delande/and-python.git'

you should have the copy in the _and-python_ directory.

If later, you want to update your local copy, use:

`git pull`

You may also use graphical interfaces such as _gitk_.

You are **STRONGLY ADVISED** not to modify any file of the local copy, as it will produce merge problems the next time you pull the repository. If you want to customize some file, make a copy elsewhere and modify it there. Users do not have the right to push changes to the Github repository. If you make some clever modification, send it to Dominique.Delande@lkb.upmc.fr who may (or may not) push it to the Github repository. 

There may also be in a near future some very selected users with read/write rights.
 