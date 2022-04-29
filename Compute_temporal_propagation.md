The script _prop/compute_prop.py_ can be used to propagate in time an initial state. 

I **strongly** recommend to use it from a directory which is not the one of the _and-python_ repository (e.g. obtained using git).

Suppose you have created your local git repository by cloning the main one:

 `git clone git@github-and-python:delande/and-python.git`

or created a local copy by any method you like, in the directory _~/git/and-python_. Then, you copy the parameter file in a local directory:

`cd your_local_directory`

`cp ~/git/and-python/prop/params_1d.dat .`

(or _params_2d.dat_ depending on what you want to run).

Then, the script can be simply ran using the command:

 `python ~/git/and-python/prop/compute_prop.py params_1d.dat`

or, if you want to use MPI:

 `mpiexec -n NN python ~/git/and-python/prop/compute_prop.py params_1d.dat`

where NN is the number of cores for the parallel computation.

Two exemples of (working?) parameter files are given. The _params_1d_so.dat_ and _params_1d_so_jj.dat_ are apparently buggy |-(.

### params_1d.dat ###
The script can be ran from