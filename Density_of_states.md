The density of states (per unit volume) is related to the spectral function. Indeed, it is (_d_ is the dimension):

<img src="https://render.githubusercontent.com/render/math?math=\Large{\nu(E)=\int{\frac{d^d\bf{k}}{(2\pi)^d}\%20<\bf{k}|\overline{\delta(H-E)}|\bf{k}>}}">

This is nothing but the trace of delta(H-E), which can be also written in configuration space (L^d is the volume of the system, not necessarily a cube...):

<img src="https://render.githubusercontent.com/render/math?math=\Large{\nu(E)=\int{\frac{d^d\bf{r}}{L^d}\%20<\bf{r}|\overline{\delta(H-E)}|\bf{r}>}}">

If we assume that the disorder is statistically invariant by tranlation, the average is the same at any position **r** so that it reduces to:

<img src="https://render.githubusercontent.com/render/math?math=\Large{\nu(E)=<\bf{r}|\overline{\delta(H-E)}|\bf{r}>=A_\bf{r}(E)}">

The density of states is thus nothing but the spectral function for an initial state being a delta-function at any point in space. This is the method used by the script _compute_spectral_function.py_ when the initial state type _point_ is chosen.

A better method is to additionally average over the position \bf{r}. This can be done by using an initial state with random spatially uncorrelated values of the wavefunction on all sites. This is what is done when the initial state type _random_ is chosen. This is the recommended setting for computing the density of states.
