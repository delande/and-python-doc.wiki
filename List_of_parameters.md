This page describes the available parameters in a parameter file, listed by section (see [List of sections](List_of_sections)). This list should be exhaustive. If there is some unexpected error/problem dealing with parameters or sections, the code is contained in _anderson/io.py_ in the routine _parse_parameter_file_ at the beginning of the file.

 Each parameter has a type (integer, float or strong) and is either mandatory (if the section exists) or optional (there is then a default value). Each parameter is specified in the parameter file, in the relevant section, by:

`parameter_name = value`


### **[System]** section
* _dimension_: int, optional (default: 1). The dimension of the system. Can be any positive integer. Well tested for _dimension_=1, 2 and 3. Only hyper-rectangular grids and hyper-rectangular geometries are supported.  

### **[Disorder]** section

### **[Averaging]** section
* _n_config_: int, optional (default: 1). Total number of disorder configurations over which the averaging is performed. For a MPI run, the code performs the same number of configurations per process, so that the total number of configurations is the smallest integer multiple of the number of processes, larger or equal to _n_config_.
### **[Spin]** section

### **[Nonlinearity]** section

### **[Wavefunction]** section

### **[Propagation]** section

### **[Measurement]** section

### **[Spectral]** section

### **[Diagonalization]** section

### **[Lyapounov]** section

