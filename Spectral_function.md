The spectral function for the normalized state \psi is defined as (sometimes modulo a factor 2*pi):

![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=A_\psi(E)=\langle\psi|\overline{\delta(H-E)}|\psi\rangle

where H is the Hamiltonian and the overline denotes averaging over disorder configurations. By construction, it is normalized to unity:

![f2]

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\int{A_\psi(E)dE}=1

and its average value is:

![f3]

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\int{A_\psi(E)EdE}=\langle\psi|\overline{H}|\psi\rangle

### Schroedinger equation

The spectral function can be computed by Fourier transform of the autocorrelation
function:

<img src="https://render.githubusercontent.com/render/math?math=\Large{C(t) = <\psi(0)|\psi(t)> = <\psi(0)|\mathrm{e}^{-iHt}|\psi(0)>}">

and:

<img src="https://render.githubusercontent.com/render/math?math=\Large{A_\psi(E)=\frac{1}{\pi}\Re\int_0^{\infty}{\overline{C(t)}\mathrm{e}^{iEt}dt}=\frac{1}{\pi}\Re\int_0^{\infty}{\overline{<\psi(0)|\mathrm{e}^{-iHt}|\psi(0)>}\mathrm{e}^{iEt}dt}}">

<!---
![f4]

[f4]: http://chart.apis.google.com/chart?cht=tx&chl=A_\psi(E)=\frac{1}{\pi}\Re\int_0^{\infty}{\overline{\langle\psi|\mathrm{e}^{-iHt}|\psi\rangle}\mathrm{e}^{iEt}dt}
-->

\psi(t) is computed using the [Temporal propagation](Temporal_propagation) method.
For the standard
spectral function, \psi(0) is a plane wave, but the program allows any initial
state. 

One has to specify the required energy resolution (which will give the total
propagation time 2\pi/energy_resolution) and the total energy range: because of 
the performed FFT, the spectrum is folded in an interval Delta E = 2\pi/dt,
where dt is the elementary time step for propagation. Thus, the program uses 
dt=2\pi/energy_range. The spectrum is output in the energy range chosen by the user.

Note that the CPU time spent in the Fourier transform 
time->energy is usually negligible.

### Gross-Pitaevskii equation

The spectral function can be computed in the interacting case, simply as the
Fourier transform of C(t), but there are various possibilities. One may, in the definition of the spectral function, incorporate or not the nonlinear interaction. That is define the function C(t) by:

<img src="https://render.githubusercontent.com/render/math?math=\Large{C(t) = <\psi(0)|\psi(t)> = <\psi(0)|U(t)|\psi(0)>}">