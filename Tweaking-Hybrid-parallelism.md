# Recent experiences with MPI_PROCESS and N_THREADS

My intention was to explore given possibilities to control the number of threads for a single mesh and assign meshes to specific MPI processes. These options are parameters of &MESH namelist group in FDS input files.

First let's review what the official docs say about this feature.

> However, it is possible to assign more than one mesh to a single process, and it is possible to assign more
than one process to a single processor.


## Controlling verbose output

Excerpt from docs

>  One other useful parameter for larger MPI jobs is called VERBOSE on the MISC line. This logical parameter sup-
presses information related to MPI process and OpenMP thread assignments that is printed to the diagnostic
output ﬁles. By default, its value is .TRUE. for MPI jobs involving 50 or less processes, and .FALSE. for
larger jobs

## Defaults for MPI run

The recommended way of running multiple meshes is to limit number of threads to 1 using OMP_NUM_THREADS=1.

> add rationale behind this

## Increase number of threads for a single mesh

The intention of the first example is to increase the number of threads for the largest mesh.

FDS input file

```bash
&MESH ID='Mesh01', IJK=137,189,72, XB=0.0,27.4,19.0,56.8,-0.2,14.2/
&MESH ID='Mesh02', IJK=119,216,72, XB=27.4,51.2,19.0,62.2,-0.2,14.2, N_THREADS=2 /
&MESH ID='Mesh03-a', IJK=75,246,72, XB=51.2,66.2,13.0,62.2,-0.2,14.2/
&MESH ID='Mesh03-b', IJK=76,246,72, XB=66.2,81.4,13.0,62.2,-0.2,14.2/
&MESH ID='Mesh04-a', IJK=85,216,72, XB=81.4,98.4,19.0,62.2,-0.2,14.2/
&MESH ID='Mesh04-b', IJK=85,216,72, XB=98.4,115.4,19.0,62.2,-0.2,14.2/
```

MPI command

`mpirun -np 6 -genv OMP_NUM_THREADS=1 fds`

FDS output

```bash
Mesh 1 is assigned to MPI Process 0
Mesh 2 is assigned to MPI Process 1
Mesh 3 is assigned to MPI Process 2
Mesh 4 is assigned to MPI Process 3
Mesh 5 is assigned to MPI Process 4
Mesh 6 is assigned to MPI Process 5
```

## References

- [Assign FDS Meshes to Specific MPI Processes - PyroSim Tutorials by Thunderhead Engineering](https://www.thunderheadeng.com/2015/12/assign-fds-meshes-to-specific-processes/)



