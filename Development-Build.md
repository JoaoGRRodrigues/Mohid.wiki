<!-- generated from docs/manual/development/build/README.md by scripts/wiki_sync.py; do not edit here -->

# Build

Compiling, makefiles, Doxygen and version control.

## Pages

- [Compilation preprocessor settings](Development-Build-Compilation-preprocessor-settings) — During compilation of the MOHID source code, at preprocessing time, depending on the definition and values of preprocessor variables, different region…
- [Compile MohidWater for Debian Linux](Development-Build-Compile-mohidwater-for-debian-linux) — Compile Mohid for Debian linux
- [Compiling](Development-Build-Compiling) — Mohid can be compiled using different compilers under different operative systems.
- [Compiling Mohid with MPI](Development-Build-Compiling-mohid-with-mpi) — To compile Mohid with Compaq Visual Fortran 6.6c using MPI (MPICH2) in Windows please follow this steps:
- [Compiling Mohid with OpenMP](Development-Build-Compiling-mohid-with-openmp) — To compile Mohid with IFC using OpenMP please follow these steps:
- [Compiling with CVF](Development-Build-Compiling-with-cvf) — Please follow these instructions step by step and until the end:
- [Compiling with IFC](Development-Build-Compiling-with-ifc) — Please follow these instructions step by step and until the end:
- [Compiling with IFC 11](Development-Build-Compiling-with-ifc-11) — Please follow these instructions step by step and until the end:
- [Dbx](Development-Build-Dbx) — dbx is a command-line based debugger. It debugs any executable compiled with symbolic information (usually with the \-g option).
- [Open64](Development-Build-Open64) — It is implemented in the MOHID linux makefile and successfully builds MOHID. The MOHID build with openf95 requires that the hdf5 libraries be compiled…
- [Stack overflow](Development-Build-Stack-overflow) — Stack overflows are a most recurrent problem in MOHID largest applications. In windows systems stack memory must be pre-reserved and is the memory whe…

## Short entries

### Largeaddressaware

In the Compaq fortran compiler use this option in the linker in order to handle files > 2GB.

```
/LARGEADDRESSAWARE
```

