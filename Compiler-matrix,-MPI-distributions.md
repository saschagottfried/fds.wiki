## Commercial compilers

- Intel Parallel Studio 2018
- Intel Parallel Studio 2019

## Supported FOSS compilers

- gfortran-6.3 
- gfortran-7.2
- gfortran-7.3
- gfortran-8.1

> A good introduction to [GCC optimization and use of `CFLAGS` and `CXXFLAGS`](https://wiki.gentoo.org/wiki/GCC_optimization) is provided by Gentoo Linux Wiki.

## Compiler Support for the Fortran 2008 Standard

- [Fortran 2008 wiki](http://fortranwiki.org/fortran/show/Fortran+2008+status)

I could not find a difference in docs about support of Fortran 2008 standard between gfortran-6 and gfortran-7.

- [gfortran-7 Fortran 2008 status](https://gcc.gnu.org/onlinedocs/gcc-6.3.0/gfortran/Fortran-2008-status.html#Fortran-2008-status)
- [gfortran-6 Fortran 2008 status](https://gcc.gnu.org/onlinedocs/gcc-7.3.0/gfortran/Fortran-2008-status.html#Fortran-2008-status)

## Open MPI

**Releases**

current stable release
- [3.1](https://www.open-mpi.org//software/ompi/v3.1/)

still supported
- [3.0](https://www.open-mpi.org//software/ompi/v3.0/)
- [2.1](https://www.open-mpi.org//software/ompi/v2.1/)

not supported
- 2.0


## Toolchain updates

The binutils and GCC packages are rarely updated in stable release updates. Newer versions of the toolchain packages can be found in PPAs instead.

- [Toolchain updates](https://wiki.ubuntu.com/ToolChain#Toolchain_Updates)


## Supported systems 

- CentOS 7.4
- Ubuntu 14.04
- Linux Mint 
- Debian Stretch (9.4)
  - gfortran-6
  - libopenmpi2
