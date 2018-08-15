# What did not work and why?

## Build FDS on Trusty with GNU 4.8.4 and Open MPI 1.6.X

The assumption was to build sources with distribution packages. 

- install software dependencies
- https://packages.ubuntu.com/trusty/openmpi-bin

```bash
$ sudo apt-get install libopenmpi-dev openmpi-bin gfortran 
```

Adjusted `makefile` to use Open MPI compiler wrapper `mpif90.openmpi`.
This resulted in a compilation error in `func.f90` file. 