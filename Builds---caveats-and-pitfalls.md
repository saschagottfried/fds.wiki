# Build FDS on Ubuntu 14.04 (Trusty) with GNU 4.8.4 and Open MPI 1.6.5

The assumption was to build FDS sources with Ubuntu Trusty (14.04) distribution packages. The build environment was running on a Vagrant Hyper-V host machine.

Install software dependencies
- https://packages.ubuntu.com/trusty/openmpi-bin

```bash
$ sudo apt-get install build-essential libopenmpi-dev openmpi-bin gfortran 
```

Open MPI 1.6.5 ships with compiler wrapper [`mpif90.openmpi`](http://manpages.ubuntu.com/manpages/trusty/man1/mpif90.openmpi.1.html) - different to [`mpifort`](http://manpages.ubuntu.com/manpages/xenial/man1/mpif90.openmpi.1.html) in more recent versions.

```bash
$ mpif90.openmpi --show:me
gfortran -I/usr/lib/openmpi/include -pthread -I/usr/lib/openmpi/lib -L/usr//lib -L/usr/lib/openmpi/lib -lmpi_f90 -lmpi_f
77 -lmpi -ldl -lhwloc
```

Adjusted FDS `makefile` to use Open MPI compiler wrapper `mpif90.openmpi`.

> mpi_gnu_linux_64 : FCOMPL = mpif90.openmpi

This resulted in a compilation error in `func.f90` file. 

```bash
mpif90.openmpi -c -m64 -O2 -std=f2008 -fall-intrinsics -cpp -DGITHASH_PP=\"-\" -DGITDATE_PP=\""\"" -DBUILDDATE_PP=\""Aug
 15, 2018  07:57:58\"" -DCOMPVER_PP=\"\"  -fopenmp ../../Source/func.f90
../../Source/func.f90:3373.14:

CHARACTER(LEN=MPI_MAX_LIBRARY_VERSION_STRING) :: MPILIBVERSION
              1
Error: GNU Extension: Symbol 'mpi_max_library_version_string' is used before it is typed at (1)
../../Source/func.f90:3389.42:

CALL MPI_GET_LIBRARY_VERSION(MPILIBVERSION,MPILIBLENGTH,IERR)
                                          1
Error: Symbol 'mpilibversion' at (1) has no IMPLICIT type
make: *** [func.o] Error 1
```

Updating GCC/GFortran to 4.8.5 using [Ubuntu Toolchain PPA for updates from release branches](https://wiki.ubuntu.com/ToolChain#Distribution_Packages) did not work as expected.