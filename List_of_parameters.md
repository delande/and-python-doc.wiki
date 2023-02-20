Back to [Parameter file](Parameter_file)         

Back to [List of sections](List_of_sections)

***

This page describes the available parameters in a parameter file, listed by section (see [List of sections](List_of_sections)). This list should be exhaustive. If there is some unexpected error/problem dealing with parameters or sections, the code is contained in _anderson/io.py_ in the routine _parse_parameter_file_ at the beginning of the file.

 Each parameter has a type (integer, float, boolean or string) and is either mandatory (if the section exists) or optional (there is then a default value). Each parameter is specified in the parameter file, in the relevant section, by:

`parameter_name = value`


### **[System]** section
* _dimension_: int, optional (default: 1). The dimension of the system. Can be any positive integer. Well tested for _dimension_=1, 2 and 3. Only hyper-rectangular grids and hyper-rectangular geometries are supported.  
* _size_1_, _size_2_...: float, mandatory. The size of the system along each axis, for the _dimension_ dimensions. Sizes beyond _dimension_ are ignored. 
* _delta_1_, _delta_2_...: float, mandatory. The spatial discretisation step along each axis. 
* _boundary_condition_1_, _boundary_condition_2_...: string, mandatory. The boundary condition along each axis. Can be either _periodic_ or _open_.
* _one_over_mass_: float, optional (default: 1.0). The inverse of the mass is the kinetic energy of the system p^2/2m. _one_over_mass_=2.0 together wtith _delta_i_=1.0 might be useful for simulating the Anderson model 
* _use_mkl_fft_: boolean, optional (default: True). Whether to use the MKL library for Fast Fourier transforms. If False, or if the MKL library is not found, the _numpy.fft_ routines are used.
* _use_mkl_random_: boolean, optional (default: True). Whether to use the MKL library for Random Number generation. If False, or if the MKL library is not found, the _numpy.random_ routines are used.
* _reproducible_randomness_: boolean, optional (default: True). If True, the same randomness is generated for each run of the program, both for the disorder and for the initial state (if its type is such that it has some randomness). The same results should be obtained for each run of the program, including for the serial version  or the MPI version. If False, a random seed for the RNG is used for each run, producing a slightly different result.
* _custom_seed_: integer, optional (default: 0). If _reproducible_randomness is False, this parameter is ignored. If it is True, the seed used for RNG is chosen as 1234+_custom_seed_ for the generation of the disorder and 2345+_custom_seed_ for the generation of the initial state (if it is a type that has some tandom properties).
 

### **[Disorder]** section
_type_: string, optional (default: anderson_gaussian). The disorder type. The known types are:
* _anderson_gaussian_: Gaussian distribution on each site, uncorrelated.
* _anderson_uniform_: Uniform distribution on each site, uncorrelated.
* _anderson_cauchy_: Cauchy (Lorentzian) distribution on each site, uncorrelated (not tested).
* _regensburg_: Gaussian distribution on each site, with Gaussian spatial correlation function.
* _konstanz_: speckle (Rayleigh) distribution on each site, with Gaussian spatial correlation function.
* _nice_: same as anderson_uniform, with additional non-diagonal disorder. Works only in dimension 1, without spin.
Other types, such as _speckle_ or _singapore_, are not yet implemented.

Other parameters are:
* _correlation_length_: float, optional (defautl:0.0). The correlation length for correlated disorder types. Isotropic in the current version, but anistropic should be added. For Gaussian correlation, the spatial correlation function is proportional to exp(-0.5*r^2/(correlation_length)^2).
* _V0_: float, optional (default: 0.0). **The disorder strength**. For uniform distribution, the random disorder is chosen uniformly in [-V0/2,V0/2]. For Gaussian distribution, it is a normal distribution with zero mean and V0^2 variance, i.e. P(V)=exp(-0.5*V^2/V0^2)/sqrt(2*pi*V0^2). Takes automatically into account the correlation length for correlated potentials.
* _non_diagonal_disorder_strength_: float, optional (default: 0.0). The non diagonal disorder strength for the _nice_ disorder type.
* _b_: int, optional (default: 1). The number of lower diagonals for the _nice_ disorder type.
* _randomize_hamiltonian_: boolean, optional (default: True). Whether to use a different disorder realization for each configuration.

### **[Averaging]** section
* _n_config_: int, optional (default: 1). Total number of disorder configurations over which the averaging is performed. For a MPI run, the code performs the same number of configurations per process, so that the total number of configurations is the smallest integer multiple of the number of processes, larger or equal to _n_config_.

### **[Spin]** section
* _spin_one_half_: boolean, optional (default: False). If False, the code will not use any internal degree of freedom. If True, each site has 
a 2-component spinor. Currently tested only in dimension 1.
* _gamma_: float, optional (default: 0).
* _Omega_: float, optional (default: 0).
* _beta_: float, optional (default: 0).
* _delta_: float, optional (default: 0).
* _h_: float, optional (default: 0). These 5 parameters refer to the strength of various operators in the Hamiltonian: spin-orbit coupling, spin components, etc. Refer to the _anderson/hamiltonian.py_ file for the definition of the parameters and operators.
 

### **[Nonlinearity]** section
* _g_over_volume_: float, optional (no default). As the wavefunction is normalized to unity over the volume of the system, 1/volume is the average density rho0. Thus this parameter, if present, is g*rho0. Used in the simulations of the Gross-Pitaevskii equation.
* _g_: float, optional (default: 0.0). If _g_over_volume_ is not present, the parameter _g_ is used as the nonlinear strength in the Gross-Pitaevskii equation.

### **[Wavefunction]** section
 _initial_state_: string, mandatory. The initial wavefunction before temporal propagation or for the calculation of a spectral function. The following types are supported:
* _plane_wave_: a plane wave characterized by its momentum (=wave vector).
* _gaussian_wave_packet_: a Gaussian wave packet charaterized by its average momentum and its width along each spatial dimension.
* _chirped_wave_packet_: like a Gaussian wave packet, but with additional chirp along each direction.
* _random_: a state with complex Gaussian random amplitude on each site. Should be used for computing the density of states.
* _gaussian_with_speckle_: the sum of a standard gaussian wavepacket and of a speckle gaussian wavepacket. The speckle component is simply the standard gausian wavepacket multiplied by a complex Gaussian random number.
* _gaussian_randomized_: a spatially Gaussian enveloppe, but with complex Gaussian random amplitude on each site. Do not use, unless you konw exactly what you are doing.
* _point_: a state localized on a single site, at the origin (used for computing a density of states, but superseeded by random).
* _multi_point_: for debugging only. A state localized on a sub-grid. Do not use, unless you know exactly what you are doing.

Other parameters are:
* _k0_over_2_pi_1_, _k0_over_2_pi_2_...: float, mandatory for _plane_wave_, _gaussian_wave_packet_ and _chirped_wave_packet_. This is the wavevector (divided by 2*pi) along each axis. It should be compatible with periodic boundary conditions, that is _k0_over_2_pi_*_size_ 
should be an integer along each axis. It is rounded (i.e. modified) so that this condition is met. 
* _sigma_0_1_, _sigma_0_2_...: float, mandatory for _gaussian_wave_packet_, _chirped_wave_packet_ and _gaussian_randomized_. This is the size of the wavepacket along each direction, so that the modulus (not squared) of the wavefunction is proportional to exp(-0.5*x^2/sigma_0^2) along each axis. 
* _chirp_1, chirp_2_...: float, optional (default: 0.0). This is the chirp factor along each axis, for _chirp_wave_wacket_. It corresponds to a Gaussian wave packet multiplied by exp(i*chirp*x^2) along each axis.
* _randomize_initial_state_: boolean, optional (default: False). Whether to take a different initial state fro each configuration. Meaningful only for _gaussian_with_speckle_, _gaussian_randomized_ and _random_ types.
* _wfc_correlation_length_: float, mandatory for _gaussian_with_speckle_. This is the correlation length of the speckle, so that its spatial correlation function is proportional to exp(-0.25*(r/wfc_correlation_length)**2).
* _epsilon_speckle_: float, optional (default: 0.0). Used only for _gaussian_with_speckle_. The weight of the speckle component with respect to the standard gaussian wavepacket. 0.0 is a pure gaussian wavepacket, infinity is a pure speckle. Everything is normalized by dividing by sqrt(1+epsilon_speckle**2).
* _minimum_distance_: float, optional (default: 0.0). For debugging by experts only. Step of the sub-grid when using _multi_point_ type. Do not use, unless you know exactly what you are doing.
* _teta_: float, optional (default: 0.0). For spin systems, the angle defining the internal spin-1/2 state.
* _teta_measurement_: float, optional (default: 0.0). For spin systems, the angle of the spin-1/2 state avec which to project after propagation.

### **[Propagation]** section
* _method_: string, optional (default: che). This is the numerical method to use for temporal propagation. Can be either _che_ (Chebyshev method) or _ode_ (using the scipy.integrate.ode routine). _che_ is usually faster (roughly one order of magnitude), except for Gross_Pitaevskii with strong nolinearity.
* _accuracy_: float, optional (default: 1.e-6). The accuracy of the integrator. 1.e-6 is usually a good compromise. Larger values can produce bullshit. Smaller values slightly increase the CPU time, although the cost is usually modest.
* _data_layout_: string, optional (default: complex). The wavefunction is represented by a complex multi-dimensional array. Internally, t can be stored as a complex numpy array (if _data_layout_=complex) or as two consecutive real numpy arrays storing the real and imaginary parts (if _data_layout_=real). It should not affect the results, but the speed can be slightly different because of it uses the cache. The differences in speed is most often very small, so that this parameter can be safely omitted. 
* _t_max_: float, optional (default: 0.0). The total propagation time. Should not be needed for the calculation of the spectral function. Bug to be fixed.
* _delta_t_: float, optional (default: 0.0). The time step for the temporal propgation. Note that the default value 0.0 is very stupid, as it crashes the program (bug to be fixed). Internally, the program may use smaller time steps, but it is guaranteed to pause at each mutiple of _delta_t_, restarting until _t_max_. This is an important parameter, especially for the Chebyshev method. A too small value will produce a small maximum Chebyshev order (printed at the end of the calculation), reducing efficiency. A too large value for the Gross-Pitaevskii equation using the Chebyshev method will produce a too large maximal nonlinear phase (printed at the end of the calculation). A nonlinear phase below 1.e-2 means that the calculation is ok. Between 1.e-2 and 1.e-1, be careful.  Above 1.e-1, the results are almost surely rotten.
* _want_ctypes_: boolean, optional (default: True). Most routines are written in Python, with the help of Numpy and Scipy (whose internal routines may be written in C). For the most computationally intensive routines, one can use instead a specific C code using the 
[ctypes](https://docs.python.org/3/library/ctypes.html) library. This may speed up the code by one order of magnitude. The details are described in the [Use of ctypes](Use_of_ctypes) page. If you want to use these ctypes routines, set _want_ctypes_ to True. Otherwise, pure Python routines are used. Note that it may happen that ctypes is not available on your system, or that it cannot find the requested routines. in such a case, a message is printed and the Python version is used.
* _accurate_bounds_: boolean, optional (default: False). When the Chebyshev method is used, one must find an interval on the real axis containing all the spectrum of the Hamiltonian (otherwise, disaster guaranteed). By default, the program uses conservative bounds which should never fail. If _accurate_bounds_ is True, the program tries to optimise the bounds. this may speed up the code (reducing the order of the Chebyshev expansion), but has an initial cost to find optimized bounds. If _t_max_ is very large, this optimization may be worth the extra cost.

### **[Measurement]** section
* _delta_t_dispersion_: float, optional (default: _delta_t_ from the [Propagation] section). The temporal propagation code can measure several observables. The ones under the name "dispersion" are expectation values of position, momentum, energy... Which quantities are computed depend on the other parameters in this section (see below). They are all printed in a file named _dispersion.dat_.
They are computed for times multiple of _delta_t_dispersion_. If _delta_t_dispersion_ is not an integer multiple of _delta_t_, the latter parameter is adjusted. In each line of _dispersion.dat_, the first column is the time, the other columns the various quantities measured.
* _dispersion_position_: boolean, optional (default: False). Whether the expectation value of the position along each axis is computed at times multiple of _delta_t_dispersion_ and printed in _dispersion.dat_.
* _dispersion_position2_: boolean, optional (default: False). Whether the expectation value of the squared position along each axis is computed at times multiple of _delta_t_dispersion_ and printed in _dispersion.dat_. 
* _dispersion_momentum_: boolean, optional (default: False). Whether the expectation value of the momentum along each axis is computed at times multiple of _delta_t_dispersion_ and printed in _dispersion.dat_.
* _dispersion_energy_: boolean, optional (default: False). Whether the expectation value of the energy is computed at times multiple of _delta_t_dispersion_ and printed in _dispersion.dat_. Both the total energy (conserved during the temporal evolution, even for the nonlinear Gross-Pitaevskii equation) and the nonlinear energy (zero for the Schroedinger equation) are computed and printed.
* _autocorrelation_: boolean, optional, default: False). Whether the autocorrelation function <\psi(0)|\psi(t)> is computed at times multiple of _delta_t_dispersion_ and printed in _dispersion.dat_.
* _dispersion_variance_: boolean, optional (default: False). If set to True, not only the average values (averaged over disorder realizations) of the quantum expectation values are computed, but also the variances over disorder_realizations. Not to be confused with the 'quantum" variance, such as the <O^2>-<O>^2, with O an observable and <> denotes the expectation value.
* _delta_t_density_: float, optional (default: _t_max_ from the [Propagation] section). This is how often the density in configuration space or momentum space, or the g1 function is measured and printed in files named _density_intermediate_XX.dat_, _density_momentum_intermedaite_XX.dat_ and/or g_1_intermediate_XX.dat_, where _XX_ is an integer measuring the time XX*_delta_t_density_ at which the density is measured and printed.
* _density_: boolean, optional (default: False). Whether to measure and print the density in configuration space (see parameter _delta_t_density_).
* _density_momentum_: boolean, optional (default: False). Whether to measure and print the density in momentum space (see parameter _delta_t_density_).
* _g1_: boolean, optional (default: False). Whether to measure and print the g1 coherence function (see parameter _delta_t_density_).
* _delta_t_spectral_function_: float, optional (default: _t_max_ from the [Propagation] section). This is how often the spectral function is computed and printed during the propagation. Makes little sense for the Schroedinger equation because it is identical at all times. Useless also if the parameter _spectral_function_ is False.
* _spectral_function_: boolean, optional (default: False). Whether to measure and print the spectral function during the temporal propagation. It is printed in files named _spectral_function_intermediate_XX.dat_ or _density_of_states_intermediate_XX.dat_ (depending on the _type_ of the [Wavefunction] section, where _XX_ is an integer measuring the time XX*_delta_t_spectral_function_ at which the density is measured and printed.
* _potential_: boolean, optional (default: False). Whether to print the potential in the file _potential.dat_ (useful for debugging). Averaged over disorder realisations, makes thus sense for _n_ocnfig_=1.
* _potential_correlation_: boolean, optional (default: False). If True, the code computes the spatial disorder correlation function <V(r')V(r'+r)> as a function of r (averaged over r' and disorder configurations). It is printed in the file _potential_correlation.dat_.
* _wavefunction_: boolean, optional (default: False). If True, the wavefunction in configuration space (averaged over disorder realisations) is printed in the files _wavefunction_initial.dat_ (at t=0) and _wavefunction_final.dat_ (at t=_t_max_). Mostly useful for _n_config_=1.
* _wavefunction_momentum_: boolean, optional (default: False). If True, the wavefunction in momentum space (averaged over disorder realisations) is printed in the file _wavefunction_momentum_final.dat_ (at t=_t_max_). Mostly useful for _n_config_=1. For some reason, the initial wavefunction in momentum space is not printed...
* _overlap_: boolean, optional (default: False). If True, the averaged overlap <psi(t=_t_max_)|psi(t=0)> is computed and printed in all output files. Useful for debugging the calculation of spectral function.
* _remove_hot_pixel_: boolean, optional (default: False). When the density in momentum space is computed and the initial state is a plane wave, the density has a huge peak at the initial wave vector at short time (coherent component). If _remove_hot_pixel_ is True, the density ot this point is put to 0. Makes visualisation easier.



### **[Spectral]** section
* _resolution_: float, mandatory. Resolution of the spectral function. 
* _e_min_: float, optional (no default).
* _e_max_: float, optional (no default). If both _e_min_ and _e_max_ are set, the spectral function will be computed between _e_min_ and _e_max_. The interval [_e_min_,_e_max_] must contain the entire spectrum of the Hamiltonian, otherwise a disaster will certainly takes place.
* _range_: float, not used and optional if _e_min_ and _e_max_ are set, mandatory (no default) otherwise. This sets the interval over which the spectral function is computed to [-_range_/2,+_range_/2]. 
* _n_kpm_: int, optional. This is the order of the [KPM}(https://github.com/delande/and-python-doc/wiki/Kernel_Polynomial_Method_(KPM)) method, i.e. the number of Chebyshev polynomials included in the expansion of the spectral function. By default,_n_kpm_ is  (_e_max_-_e_min_)/(2*_resolution_). The default value makes the spectral function rather smooth, but still able to resolve structures with width of the order of the energy resolution. A smaller _n_kpm_ will smooth such structures, while a larger _n_kpm_ will be more expensive and more noisy. 
* _want_ctypes_for_spectral_function_: boolean, optional (default: True). Whether to use the fast ctypes version of the code if available.
* _multiplicative_factor_for_interaction_: float, optional (default: 0.0). Only meaningful for the Gross-Pitaevskii equation with non-zero nonlinear interaction. Can be ignored otherwise. As discussed in the [Spectral function](Spectral_function) page, there are several ways to define the spectral function for the Gross-Pitavskii equation. _multiplicative_factor_for_interaction_ is the \alpha parameter in the [Spectral function](Spectral_function) page. 0 means pure Schroedinger spectral function, 1 means a pure Gross-Pitaevksii hamiltonian spectral function. Both choices do not preserve the average energy during propagation. _multiplicative_factor_for_interaction_=1/2 preserves the average energy. 

### **[Diagonalization]** section
* _method_: string, optional (default: sparse). This parameter is the method used for diagonalizing the Hamiltonian. Can be _lapack_ or _sparse_.  If equal to _lapack_, a [Lapack](http://www.netlib.org/lapack/) routine is used to fully diagonalize the Hamiltonian. If equal to _sparse_, a [scipy.sparse.linalg](https://docs.scipy.org/doc/scipy/reference/sparse.linalg.html) routine is used to compute a limited number of eigenvalues/eigenvectors. 
* _number_of_eigenvalues_: int, optional (default: 1). The number of eigenvalues computed when using sparse diagonalization.
* _targeted_energy_: float, mandatory. The energy around which eigenvalues are selected. The _number_of_eigenvalues_ selected eigenvalues are (more or less) the closest ones to _targeted_energy_.
* _IPR_min_: float, optional (default: 0.0). The smallest IPR included in the calculation.
* _IPR_max_: float, optional (default: 1.0). The largest IPR included in the calculation.
* _number_of_bins_: int, optional (default: 1). An histogram of the IPRs in the range [_IPR_min_,_IPR_max_] is built, with _number_of_bins_ bins. Note that the default value 1 is probably stupid.

### **[Lyapounov]** section
* _e_min_: float, optional (default: 0.0).
* _e_max_: float, optional (default: 0.0).
* _number_of_e_steps_: int, optional (default: 0). The localization length (inverse of the Lyapounov exponent) is computed in the energy interval [_e_min_,_e_max_] divided in _number_of_e_steps_+1 intervals. Note that the _e_min_ and _e_max_ parameters are also used in the [Spectral] section, with a different meaning, which is probably confusing. To be fixed.
* _want_ctypes_: boolean, optional (default: True). Most routines are written in Python, with the help of Numpy and Scipy (whose internal routines may be written in C). For the most computationally intensive routines, one can use instead a specific C code using the 
[ctypes](https://docs.python.org/3/library/ctypes.html) library. This may speed up the code by one order of magnitude. The details are described in the [Use of ctypes](Use_of_ctypes) page. If you want to use these ctypes routines, set _want_ctypes_ to True. Otherwise, pure Python routines are used. Note that it may happen that ctypes is not available on your system, or that it cannot find the requested routines. in such a case, a message is printed and the Python version is used. Works only in dimension 1.
* _e_histogram_: float, optional (default: 0.0). BROKEN! At the energy _e_histogram_, the code computes an histogram of the values of ther lyapounov exponent, for the various disorder configurations.
* _lyapounov_min_, _lyapounov_max_: float, optional (default: 0.0). BROKEN! Minimum and maximum for the histogram of Lyapounov. The number of bins is not set, maybe borrowed from the [Diagonalization] section. Do not use!
