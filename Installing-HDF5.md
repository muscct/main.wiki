We need to download the hdf5 source so we can compile with mpi support
```bash
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.10/hdf5-1.10.4/src/hdf5-1.10.4.tar.gz
```

## Parallel HDF5
Finally I followed the install instructions in the source code, `release_docs/INSTALL_parallel`
```bash
module load openmpi/3.1.3
CC=/apps/openmpi/3.1.3/bin/mpicc FC=/apps/openmpi/3.1.3/bin/mpif90 ./configure --enable-parallel --enable-fortran --prefix=/apps/hdf5/10.1.4-openmpi
make
make check
make install
```
Builds and install successfully :thumbsup: :thumbsup:. But fails a couple of the tests :thumbsdown:.
Module file, `1.10.4-openmpi`, in `/usr/share/modules/modulefiles/hdf5`
```TCL
#%Module -*- tcl -*-

proc ModulesHelp {} {
        puts stderr "        HDF5-openmpi is a library used for parallel I/O workloads:"
        puts stderr ""
}

module-whatis "HDF5 is a data model, library, and file format for storing and managing data. It supports an unlimited variety of datatypes, and is designed for flexible and efficient I/O and for high volume and complex data."

setenv        HDF5_DIR         /apps/hdf5/1.10.4-openmpi
setenv        HDF5_HOME        /apps/hdf5/1.10.4-openmpi
prepend-path  LD_LIBRARY_PATH  /apps/hdf5/1.10.4-openmpi/lib
prepend-path  LD_RUN_PATH      /apps/hdf5/1.10.4-openmpi/lib
prepend-path  LIBRARY_PATH     /apps/hdf5/1.10.4-openmpi/lib
prepend-path  PATH             /apps/hdf5/1.10.4-openmpi/bin
prepend-path  CPATH            /apps/hdf5/1.10.4-openmpi/include
prepend-path  MANPATH          /apps/hdf5/10.1.4-openmpi/share/man

load-module openmpi/3.1.3
```