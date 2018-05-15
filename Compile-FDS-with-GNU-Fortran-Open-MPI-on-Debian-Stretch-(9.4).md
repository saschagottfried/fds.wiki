Debian ships with GCC 6.3

```bash
vagrant@debian-9:~$ gcc --version
gcc (Debian 6.3.0-18+deb9u1) 6.3.0 20170516
Copyright (C) 2016 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

To compile FDS source we install `gfortran-6`.

```bash
vagrant@debian-9:~$ sudo apt-get install gfortran-6
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  libgfortran-6-dev libgfortran3
...
Setting up gfortran-6 (6.3.0-18+deb9u1) ...
```

Install `Open MPI` to support parallel execution with MPI and provide compiler wrappers used in `Makefile`.

```bash
vagrant@debian-9:~$ sudo apt-get install libopenmpi-dev
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  autotools-dev libfabric1 libhwloc-dev libhwloc-plugins libhwloc5
  libibverbs-dev libibverbs1 libltdl-dev libltdl7 libnl-3-200
  libnl-route-3-200 libnuma-dev libnuma1 libopenmpi2 libpciaccess0
  libpsm-infinipath1 librdmacm1 libtool ocl-icd-libopencl1 openmpi-bin
  openmpi-common
...`
Setting up libopenmpi2:amd64 (2.0.2-2) ...
Setting up libopenmpi-dev (2.0.2-2) ...
update-alternatives: using /usr/lib/x86_64-linux-gnu/openmpi/include to provide /usr/include/mpi (mpi) in auto mode
Setting up openmpi-bin (2.0.2-2) ...
update-alternatives: using /usr/bin/mpirun.openmpi to provide /usr/bin/mpirun (mpirun) in auto mode
Processing triggers for libc-bin (2.24-11+deb9u3) ...
```