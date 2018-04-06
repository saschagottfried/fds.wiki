[Intel® Math Kernel Library Link Line Advisor](https://software.intel.com/en-us/articles/intel-mkl-link-line-advisor) helps compiling and linking.


> The Intel® Math Kernel Library (Intel® MKL) is designed to run on multiple processors and operating systems. It is also compatible with several compilers and third party libraries, and provides different interfaces to the functionality. To support these different environments, tools, and interfaces Intel MKL provides mutliple libraries from which to choose.

After selecting
- Intel product: MKL 2017
- OS: Linux
- Compiler: GNU Fortran
- Architecture: 64 Bit
- Linking: dynamic
- Threading: OpenMP
- OpenMP librar: GNU
- Cluster library: BLACS
- MPI library: Open MPI

Linking dynamically was recommended by: [Princeton Research computing](https://www.princeton.edu/researchcomputing/faq/how-to-build-using-intel-mkl/)

```
 -L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_ilp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_ilp64 -lgomp -lpthread -lm -ldl
```

snippet from FDS build: Full Linker line

````
mpifort -m64 -O2 -std=f2008 -ffpe-summary=none -cpp -DGITHASH_PP=\"-\" -DGITDATE_PP=\""\"" -DBUILDDATE_PP=\""Apr 05, 2018  21:48:34\"" -DCOMPVER_PP=\"\" -DWITH_MKL -I/opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/include -fopenmp -o fds_mpi_gnu_linux_64 prec.o cons.o devc.o data.o type.o mesh.o func.o smvv.o irad.o turb.o soot.o ieva.o pois.o scrc.o radi.o evac.o gsmv.o geom.o part.o vege.o ctrl.o samr.o dump.o hvac.o mass.o read.o wall.o fire.o divg.o velo.o pres.o init.o main.o -L/opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/lib/intel64 -Wl,--no-as-needed -lmkl_gf_ilp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_ilp64 -lgomp -lpthread -lm -ldl
````

Linking dynamically reduces size significantly to 11MB.

````
vagrant@ubuntu-14:/vagrant/Build/mpi_gnu_linux_64$ ls -lah fds_mpi_gnu_linux_64
-rwxrwxr-x 1 vagrant vagrant 11M Apr  5 21:49 fds_mpi_gnu_linux_64
````

Show shared libraries dependencies:

```
vagrant@ubuntu-14:/vagrant/Build/mpi_gnu_linux_64$ ldd fds_mpi_gnu_linux_64
        linux-vdso.so.1 =>  (0x00007ffe80d41000)
        libmkl_gf_ilp64.so => /opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/lib/intel64_lin/libmkl_gf_ilp64.so (0x00007f21d5e29000)
        libmkl_gnu_thread.so => /opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/lib/intel64_lin/libmkl_gnu_thread.so (0x00007f21d484c000)
        libmkl_core.so => /opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/lib/intel64_lin/libmkl_core.so (0x00007f21d2718000)
        libmkl_blacs_openmpi_ilp64.so => /opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/lib/intel64_lin/libmkl_blacs_openmpi_ilp64.so (0x00007f21d24a9000)
        libgomp.so.1 => /usr/lib/x86_64-linux-gnu/libgomp.so.1 (0x00007f21d2273000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f21d2054000)
        libgfortran.so.4 => /usr/lib/x86_64-linux-gnu/libgfortran.so.4 (0x00007f21d1c81000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f21d197b000)
        libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f21d1776000)
        librt.so.1 => /lib/x86_64-linux-gnu/librt.so.1 (0x00007f21d156e000)
        libutil.so.1 => /lib/x86_64-linux-gnu/libutil.so.1 (0x00007f21d136b000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f21d1153000)
        libquadmath.so.0 => /usr/lib/x86_64-linux-gnu/libquadmath.so.0 (0x00007f21d0f14000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f21d0b4b000)
        /lib64/ld-linux-x86-64.so.2 (0x0000561b0dfa0000)
```

Running FDS leads to this error message:

```
vagrant@ubuntu-14:~$ time env OMP_NUM_THREADS=1 /opt/openmpi-3.0.0/bin/mpirun  /vagrant/Build/mpi_gnu_linux_64/fds_mpi_gnu_linux_64 /vagrant/Verification/Pressure_Solver/
duct_flow_glmat.fds

 Using GLMAT as pressure solver. List of H unknown numbers per proc:
 MYID=       0, NUNKH_LOCAL=    4071
 MYID=       1, NUNKH_LOCAL=    4096
 MYID=       2, NUNKH_LOCAL=    4096
 MYID=       3, NUNKH_LOCAL=   20480
GET_H_MATRIX_LUDCMP CLUSTER_SOLVER Sym Factor: The following ERROR was detected:    -1

STOP: FDS was improperly set-up (CHID: duct_flow_glmat)

STOP: FDS was improperly set-up (CHID: duct_flow_glmat)
```

Obviously we missed to set up Fortran 95 interface `BLAS95`. This changed the linker line to:

````bash
 ${F95ROOT}/lib/intel64/libmkl_blas95_ilp64.a -L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_ilp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_ilp64 -lgomp -lpthread -lm -ldl
````

FDS Build: Linker line

````bash
mpifort -m64 -O2 -std=f2008 -ffpe-summary=none -cpp -DGITHASH_PP=\"-\" -DGITDATE_PP=\""\"" -DBUILDDATE_PP=\""Apr 05, 2018  22:08:23\"" -DCOMPVER_PP=\"\" -DWITH_MKL -I/opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/include -fopenmp -o fds_mpi_gnu_linux_64 prec.o cons.o devc.o data.o type.o mesh.o func.o smvv.o irad.o turb.o soot.o ieva.o pois.o scrc.o radi.o evac.o gsmv.o geom.o part.o vege.o ctrl.o samr.o dump.o hvac.o mass.o read.o wall.o fire.o divg.o velo.o pres.o init.o main.o /lib/intel64/libmkl_blas95_ilp64.a -L/opt/intel/compilers_and_libraries_2017.5.239/linux/mkl/lib/intel64 -Wl,--no-as-needed -lmkl_gf_ilp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_ilp64 -lgomp -lpthread -lm -ldl
gfortran-7: error: /lib/intel64/libmkl_blas95_ilp64.a: No such file or directory
````

We replace ${F95ROOT}with ${MKLROOT}:

````bash
 ${MKLROOT}/lib/intel64/libmkl_blas95_ilp64.a -L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_ilp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_ilp64 -lgomp -lpthread -lm -ldl
````

This did not work. Alas.

According to Intel linker line advisor

> Set the F95ROOT variable. Fortran 95 interfaces are compiler-dependent. The Fortran 95 interfaces and wrappers are delivered as sources, build the appropriate library and modules with your compiler. Please see also the Intel(R) MKL User Guide

Oh, I have not done that. Ok, I stop investigating here.

