To make it easier to compile SUMMA on your system, this page serves to document versions of Part 0 of the Makefile (the user-configurable part) for different compilers, systems, and libraries. Even if you don't find what you need here, it may point you in the right direction for configuring the Makefile for your system.

Recommended use of the Makefile: Copy it to Makefile.local, edit that file to your heart's content, then build SUMMA with `make -f build/Makefile.local` from the top-level SUMMA directory. Don't include Makefile.local in any pull requests.

For the following, please use the template when adding your own configuration. Include the name of the compiler and the machine/operating system that you are using as well as the date on which this configuration worked for you.

## Template
```
Machine/operating system: 
Fortran compiler:
Comments: 
Date:

Entries in Part 0 of Makefile:
------------------------------
FC =
FC_EXE =
INCLUDES =
LIBRARIES =
```

## Configurations

### Cheyenne with ifort
```
Machine/operating system: Cheyenne (cheyenne.ucar.edu)
Fortran compiler: ifort
Comments: Before compiling, you need to load the right modules: `module load intel` and `module load mkl`. With `mkl` loaded you do not need to specify any of the lapack of blas libraries. Using the environment variables rather than 
absolute paths to specify the netCDF include files and libraries makes this more robust.
Date: 2019/08/28

Entries in Part 0 of Makefile:
------------------------------
FC = ifort
FC_EXE = ifort
INCLUDES = -I$(NCAR_INC_NETCDF)
LIBRARIES = -L$(NCAR_LDFLAGS_NETCDF) -lnetcdff
```

### Cheyenne with gfortran
```
Machine/operating system: Cheyenne (cheyenne.ucar.edu)
Fortran compiler: gfortran
Comments: Before compiling, you need to load the right modules: `module load gnu` and `module load openblas`
Date: 2019/08/28

Entries in Part 0 of Makefile:
------------------------------
FC = gfortran
FC_EXE = gfortran
INCLUDES = -I$(NCAR_INC_NETCDF) -I$(NCAR_INC_OPENBLAS)
LIBRARIES = -L$(NCAR_LDFLAGS_NETCDF) -lnetcdff -L$(NCAR_LDFLAGS_OPENBLAS) $(NCAR_LIBS_OPENBLAS)
```

