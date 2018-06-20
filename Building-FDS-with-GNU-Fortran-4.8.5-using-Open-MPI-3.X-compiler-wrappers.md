# Building FDS with GNU Fortran 4.8.5

> The motivation for building with an older GNU compiler was to build FDS from source in [Rescale](https://rescale.com) compute nodes, creating builds optimized for underlying processor architecture (Haswell/Skylake).

## Remove build flags not available for GNU 4.8.X releases

> To compile with GNU Fortran 4.8.5 disable build flag `ffpe-summary=None`

## Compiling with `O3` and `-march=native`

- failed with [FDS 6.6.0 tag](https://github.com/firemodels/fds/tree/FDS6.6.0)
- succeeded with recent [FDS master branch](https://github.com/firemodels/fds/commit/652741afdcd375ac8e79a394be4454541ba23550)

## Use linker option `-static-libgfortran`

Makefile build target to compile FDS using Intel Compiler on Linux uses `-static-intel` for whatever reasons.
To apply same reasons to a build with GNU Fortran add build flag `-static-libgfortran` to build target.

Docs

- [Influencing the linker step](https://gcc.gnu.org/onlinedocs/gcc-7.3.0/gfortran/Link-Options.html#Link-Options)
