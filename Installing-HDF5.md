So far I am just going with the current version of Intel MPI (2019.###) already installed on the system, so I have just module loaded that
```bash
module load intel/2019
```
Next we need to download the hdf5 source so we can compile with mpi support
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