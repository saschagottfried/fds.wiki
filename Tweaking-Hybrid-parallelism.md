# Recent experiences with MPI_PROCESS and N_THREADS

My intention was to explore given possibilities to control the number of threads for a single mesh and assign meshes to specific MPI processes. These options are parameters of &MESH namelist group in FDS input files.

First let's review what the official docs say about this feature.

> However, it is possible to assign more than one mesh to a single process, and it is possible to assign more
than one process to a single processor.


## Controlling output

Excerpt from docs

>  One other useful parameter for larger MPI jobs is called VERBOSE on the MISC line. This logical parameter sup-
presses information related to MPI process and OpenMP thread assignments that is printed to the diagnostic
output ﬁles. By default, its value is .TRUE. for MPI jobs involving 50 or less processes, and .FALSE. for
larger jobs


## References

- [Assign FDS Meshes to Specific MPI Processes - PyroSim Tutorials by Thunderhead Engineering](https://www.thunderheadeng.com/2015/12/assign-fds-meshes-to-specific-processes/)



