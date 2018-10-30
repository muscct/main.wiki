First just download the source
```bash
wget https://download.open-mpi.org/release/open-mpi/v3.1/openmpi-3.1.3.tar.gz
tar -xvzf openmpi-3.1.3.tar.gz
```
Then configure and build
```bash
./configure --with-cuda=/usr/local/cuda --prefix=/apps/openmpi/3.1.3
sudo make all install
```
I also created this modulefile, `3.1.3`, and installed it in the `/usr/share/modules/modulefiles/openmpi/` directory
```TCL
#%Module -*- tcl -*-

proc ModulesHelp {} {
        puts stderr "        OpenMPI is a module used for parallelising workloads in a distributed environment:"
        puts stderr "        mpirun -n 4 hostname"
}

module-whatis "The Open MPI Project is an open source Message Passing Interface implementation that is developed and maintained by a consortium of academic, research, and industry partners."

setenv        MPI_ROOT         /apps/openmpi/3.1.3
setenv        OPENMPI_HOME     /apps/openmpi/3.1.3
prepend-path  LD_LIBRARY_PATH  /apps/openmpi/3.1.3/lib
prepend-path  LD_RUN_PATH      /apps/openmpi/3.1.3/lib
prepend-path  LIBRARY_PATH     /apps/openmpi/3.1.3/lib
prepend-path  PATH             /apps/openmpi/3.1.3/bin
prepend-path  CPATH            /apps/openmpi/3.1.3/include
prepend-path  FPATH            /apps/openmpi/3.1.3/include
prepend-path  MANPATH          /apps/openmpi/3.1.3/man

conflict intel/2019
```
