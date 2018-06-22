# Running Infiniband clusters

This page is concerned with installation and maintenance issues related to multi-node clusters

## OpenMPI and Infiniband

[FDS and SMV and OpenMPI versions, Linux Cluster OS distros](https://groups.google.com/d/msg/fds-smv/5r1K2WeWf-g/kG-1uE37CgAJ)

> In searching through hardware and software requirements info in the FDS User Guide, I didn't find anything to say what versions of the OpenMPI libs are required / recommended - I know the FDS Linux pre-compiled installers are bundled with / built for OpenMPI v1.84.

> In addition, I couldn't find a specific Linux distribution recommended for use.

> I can confirm that the latest FDS works fine with the latest GNU/OpenMPI on Centos 6. You should not run into any "gotchas". For production work, we use the Intel compilers rather than GNU. They produce faster executables. I've tried several MPI variants and found little difference between them. I prefer OpenMPI as it is more flexible and works very well on our high speed Infiniband network. We typically compile 4 versions of FDS: Serial, SMP only, MPI only, and SMP/MPI. You'll have to modify the definitions in FDS_Compilation/makefile to build an MPI only version.


Kevin Van Workum
Sabalcore Computing


## Infiniband stack

### Running into MPI warrings and errors

- [issue](https://groups.google.com/forum/?fromgroups#!topic/fds-smv/eHs9P_LriyQ)

> You may not see these warnings when you run smaller jobs on a single/dual socket providing enough processors for given MPI ranks using a mechanism for transferring data between two processes via shared memory -  only be used between processes executing on the same node.

> This seems to be different for your runs on 16 and 32 meshes/processors. Given that OpenMPI wants to use "openib" as networking fabric for inter-node communication. This fails obviously with the error messages you encountered. Since there is a fallback mechanism the simulation uses another (slower) networking fabric (may be tcp) to span MPI processes over multiple nodes.

> I do not think a specific version of OpenMPI is crucial for getting all this to work. What is really important that all required components (kernel, drivers, libraries, runtime environment) work together seamlessly. This worked in the past, obviously something has changed. You need to find out the root cause. 

> Review or remind your installation procedure. Consult your adminstrator when responsibility is shared at your cluster.
> Getting such a setup to work is one task, keep it running for several months/years seems to me like another task.

> Either just repeat your whole installation procedure or use debugging techniques (like enabling verbose output) for OpenMPI to print out what is going on "behind the scenes" when things work or fail. I just completed a similar journey using Intel MPI where you can control verbose output using I_MPI_DEBUG and I_MPI_HYDRA_DEBUG. Find out how to do similar things (increase log levels) with OpenMPI.

> From my OMPI cheat sheet
> -- report-bindings
> -- report-allocation
> -- display-map
> -- verbose


> I just found some very helpful pages to follow

- [Compile and Install Mellanox device driver and verify driver ](http://ask.xmodulo.com/install-device-driver-mellanox-ethernet-card-linux.html) (verify dkms package is used to update/recompile source drivers when kernels are updated)
-  [Compile and Install OpenMPI - verify support for OpenIB with ompi_info](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/IBM%20Platform%20HPC%20Wiki/page/Use%20Intel%20MPI%20benchmarks)
- [Use Intel MPI Benchmark to run several test cases using several networking fabrics (openib, tcp)](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/IBM%20Platform%20HPC%20Wiki/page/Use%20Intel%20MPI%20benchmarks)


Vendor References
- [Mellanox OFED for LinuxRelease Notes](https://www.mellanox.com/related-docs/prod_software/Mellanox_OFED_Linux_Release_Notes_4_3-1_0_1_0.pdf)
- [OpenMPI FAQ - Default build options](https://www.open-mpi.org/faq/?category=building#default-build)
- [OpenMPI FAQ - Shared memory](https://www.open-mpi.org/faq/?category=sm#what-is-vader)