Download installer
```bash
wget https://repo.anaconda.com/archive/Anaconda2-5.3.0-Linux-x86_64.sh
```
Run the installer and follow prompts
```bash
sudo sh Anaconda2-5.3.0-Linux-x86_64.sh
```
I set the install prefix to be `/apps/anaconda/2.7`.
And created the following modulefile, `2.7` and installed it in `/usr/share/modules/modulefiles/anaconda`
```TCL
#%Module -*- tcl -*-

proc ModulesHelp {} {
        puts stderr "        Anaconda Python is a scientific distribution of Python"
        puts stderr ""
}

module-whatis "With over 6 million users, the open source Anaconda Distribution is the fastest and easiest way to do Python and R data science and machine learning on Linux, Windows, and Mac OS X. It's the industry standard for developing, testing, and training on a single machine."

setenv        PYTHONHOME       /apps/anaconda/2.7
setenv        PYTHON_HOME      /apps/anaconda/2.7
prepend-path  PATH             /apps/anaconda/2.7/bin
prepend-path  CPATH            /apps/anaconda/2.7/include
prepend-path  LD_LIBRARY_PATH  /apps/anaconda/2.7/lib
prepend-path  LIBRARY_PATH     /apps/anaconda/2.7/lib
prepend-path  LIBRARY_PATH     /apps/anaconda/2.7/lib64
prepend-path  LD_RUN_PATH      /apps/anaconda/2.7/lib
prepend-path  LD_RUN_PATH      /apps/anaconda/2.7/lib64

puts stdout "source /apps/anaconda/2.7/etc/profile.d/conda.sh"
```
Similar story for Anaconda 3.7.

## OpenMC nuances
For some reason HDF and anacoda 3.7 were not getting along. The internet suggested I try `conda install gcc` which downgraded `gcc` to 4.8. This required a recompile of openmpi and hdf-parallel with the older `gcc-4.8` compilers.