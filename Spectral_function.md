The spectral function for the normalized state \psi is defined as (sometimes module a factor 2*pi):

`A_\psi(E)=<\psi|\delta(H-E)|\psi>`

where H is the Hamiltonian. By construction, it is normalized to unity:

`\int{A_\psi(E) dE} = 1`

and its average value is:

`\int{A_\psi(E) E dE} = <\psi|H|\psi>`



 
The spectral function can be computed by Fourier transform of the autocorrelation
function C(t)=<\psi(0)|\psi(t)>, with \psi(0) an arbitrary state. For the standard
spectral function, \psi(0) is a plane wave, but the program allows any initial
state. Especially, if \psi(0) is localized on a single site, the Fourier transform
of C(t) is the local density of states, which, after configuration averaging, gives 
the average density of states per unit volume.
One has to specify the requires energy resolution (which will give the total
propagation time 2\pi/energy_resolution) and the total energy range: because of 
the performed FFT, the spectrum is folded in an interval Delta E = 2\pi/dt,
where dt is the elementary time step for propagation. Thus, the program uses 
dt=2\pi/energy_range. The spectrum is output as symmeytric around E=0, but this
is easy to change. Note that the CPU time spent in the Fourier transform 
time->energy is usually negligible.
The spectral function can be computed in the interacting case, simply as the
Fourier transform of the nonlinear C(t), but its physical meaning is not 
completely clear.