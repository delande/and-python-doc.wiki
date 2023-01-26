The script _spectral/compute_spectral_function.py_ can be used to compute either a spectral function of a density of states. 

I **strongly** recommend to use it from a directory which is not the one of the _and-python_ repository (e.g. obtained using git).

Suppose you have created your local git repository by cloning the main one:

`git clone https://github.com/delande/and-python.git`

or created a local copy by any method you like, in the directory _~/git/and-python_. Then, you copy the parameter file in a local directory:

`cd your_local_directory`

`cp ~/git/and-python/spectral/params_spectral_function_1d.dat .`

(or _params_density_of_states_1d.dat_, _params_density_of_states_2d.dat_  depending on what you want to run).

Then, the script can be simply ran using the command:

 `python ~/git/and-python/spectral/compute_spectral_function.py params_spectral_function_1d.dat`

or, if you want to use MPI:

 `mpiexec -n NN python ~/git/and-python/spectral/compute_spectral_function.py params_spectral_function_1d.dat`

where NN is the number of cores for the parallel computation.

Three examples of (working?) parameter files are given. 

If you have the message:

`Warning, no chebyshev C library found, this uses the slow Python version!`

this means that you do not use the fast C versions for some computations. This will of course slow down the calculation. If you are on a LKB machine, you should probably try to load the _compiler_ module using:

`module load compiler`

and rerun the script.


### params_spectral_function_1d.dat ###
The script runs in 1 second on my computer (3 times faster than the old version). It computes the spectral function for a 1d system with delta-correlated Gaussian potential (strength 0.2) for k=\pi/20. The interesting section of the parameter file is:
<pre>
dimension = 1
# System size in natural units
size_1 = 1000.
# Spatial discretization
delta_1 = 0.5

[Disorder]
#  Various disorder types can be used
type = anderson_gaussian
# Disorder strength
V0 = 0.2

[Wavefunction]
# Either plane_wave or gaussian_wave_packet
initial_state = plane_wave
k_0_over_2_pi_1 = 0.1

[Spectral]
resolution = 0.01
e_min= -1.
e_max= 10.
n_kpm = 1000
</pre>

The script prints (your output will be slightly different):

<pre>
Python script runs on machine : meteor
Name of python script:  /home/delande/git/and-python/spectral_function/compute_spectral_function.py
Name of parameter file: /home/delande/git/and-python/spectral_function/params_spectral_function_1d.dat

Python script started on: Thu Jan 26 17:46:57 2023

Total number of disorder realizations: 64
Number of processes: 1

Python script ended on: Thu Jan 26 17:46:58 2023
Wallclock time 0.960 seconds

KPM time             = 0.604
KPM nops             = 1.9840e+09
SPECTRUM time        = 0.349
SPECTRUM nops        = 4.9325e+08
Dummy time           = 0.006
Total number of ops  = 2.4772e+09
Total CPU time       = 0.960
(base) delande@meteor:~/git/and-python/spectral_funct
</pre>
It creates 1 file:
* _spectral_function.dat_, containing the spectral function.

_spectral_function.dat_ should contain a peak centered around energy 0.19, maximum around 5.3 and full width at half maximum around 0.12.
 
### params_density_of_states_1d.dat ###
The input file is essentially identical to _params_spectral_function_1d.dat_, except for the initial state, which is now a random delta-correlated one:
<pre>
[Wavefunction]
initial_state = random
</pre>
The script also runs in less than 3 seconds and produces 2 files:
* _density_of_states.dat_, containing the density of states.
* _temporal_autocorrelation.dat_ which contains the averaged <\psi(t=0)|\psi(t)> vs. time t. This file is normally not needed if everything goes well.

_density_of_states.dat_ should contain a (noisy) curve with a the characteristic U-shape of a 1d systems (something like 1/\sqrt{1-x^2} in the absence of disorder). The low-energy peak is slightly below 0, the high-energy one slightly above 8=2/delta_1^2.

As an exercise, you should try as initial state in the parameter file:
<pre>
[Wavefunction]
initial_state = point
</pre>
which starts from a wavefunction localized on a single site rather than a delta-correlated random one. The resulting density of states is more noisy, but should converge to the same limit when _n_config_ tends to infinity.


### params_density_of_states_2d.dat ###
This is a similar example in dimension 2, which runs in few seconds (6.5s in my case). It produces again _density_of_states.dat_ and _temporal_autocorrelation.dat_. 

The shape of the density of states is very different from the 1d case. It extends slightly below and above the zero-disorder interval [0,2/delta_1^2+2/delta_2^2=16], is essentially flat at low energy, with the remnant of the Van Hove singularity at energy 8.
