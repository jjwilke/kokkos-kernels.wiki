# Compiling

KokkosKernels exists as a stand-alone sub-package of the Kokkos Ecosystem, as well as a package within the [Trilinos Project](https://github.com/trilinos/Trilinos)

To use KokkosKernels as a stand-alone library currently requires use of the Makefile build system. To use KokkosKernels as a package within Trilinos requires use of the CMake + TriBITS build system - both are described below.

## General Requirements:

  * Compatible versions of Kokkos and KokkosKernels cloned or downloaded from https://github.com Alternatively, clone Trilinos.
  * Supported compiler and computing hardware - see Kokkos' [README](https://github.com/kokkos/kokkos/blob/master/README) for what is currently tested.
  * CUDA builds require use of the `nvcc_wrapper` script provided by Kokkos


Throughout the instructions that follow, we will refer to the paths of the Kokkos and KokkosKernels base directories by the variables `KOKKOS_PATH` and `KOKKOSKERNELS_PATH`, respectively, and assume the user is working in a Linux-like environment.


## Makefile build system:

The easiest way to build KokkosKernels as a library (or for unit-testing) is to use the `generate_makefile.bash` script provided in the KokkosKernels base directory.

A list of options that can be set via command-line arguments can be seen by passing the `--help` flag:

    ${KOKKOSKERNELS_PATH}/generate_makefile.bash --help


### Build instructions:

To build KokkosKernels, users should specify paths to Kokkos and KokkosKernels (default: assume both are cloned to the `$HOME` directory), which backends to configure (Serial, OpenMP, Pthreads, Cuda), and which architectures to support (current defaults: Intel SandyBridge for host architectures, NVIDIA Kepler sm_35 for GPU architectures). Other available options can be seen from `${KOKKOSKERNELS_PATH}/generate_makefile.bash --help`


Variable names for supported architectures and recognized by the `generate_makefile.bash` script can be see found in this list from the [Kokkos wiki](https://github.com/kokkos/kokkos/wiki/Compiling#table-43-architecture-variables)


### Basic steps for building stand-alone KokkosKernels:

  1. Create a build directory and cd there - the path to this directory will be referred to as `KOKKOSKERNELS_BUILD_PATH`

     `mkdir $KOKKOSKERNELS_BUILD_PATH/build`

     `cd $KOKKOSKERNELS_BUILD_PATH/build`

  2. Run the `generate_makefile.bash` script, or your own script that calls it, with desired options to generate a Makefile (see the following section for examples)
  3. Build and install the library

     `make install-lib`


### Sample scripts for calling `generate_makefile.bash` with different sets of options:

#### OpenMP backend, g++ compiler, Intel Skylake architecture:
**script_for_generating_makefile.sh**

     KOKKOS_PATH=${HOME}/kokkos #path to kokkos source
     KOKKOSKERNELS_PATH=${HOME}/kokkos-kernels #path to kokkos source
     CXX=g++
     KOKKOS_DEVICES="OpenMP"
     KOKKOS_ARCHS="SKX"
     
     ${KOKKOSKERNELS_PATH}/scripts/generate_makefile.bash --kokkoskernels-path=${KOKKOSKERNELS_PATH} --kokkos-path=${KOKKOS_PATH} --with-devices=${KOKKOS_DEVICES} --arch=${KOKKOS_ARCHS} --compiler=${CXX}


#### Cuda and Serial backends, nvcc_wrapper compiler, Power8 and Volta sm_70 architectures, various compilation flags
**script_for_generating_makefile.sh**

     KOKKOS_PATH=${HOME}/kokkos #path to kokkos source
     KOKKOSKERNELS_PATH=${HOME}/kokkos-kernels #path to kokkos source
     CXX=${KOKKOS_PATH}/bin/nvcc_wrapper
     KOKKOS_DEVICES="Cuda,Serial"
     KOKKOS_ARCHS="Power8,Volta70"
     CXXFLAGS="-pedantic -O3 -g -Wshadow -Wsign-compare -Wtype-limits -Wuninitialized"

     ${KOKKOSKERNELS_PATH}/scripts/generate_makefile.bash --kokkoskernels-path=${KOKKOSKERNELS_PATH} --kokkos-path=${KOKKOS_PATH} --with-devices=${KOKKOS_DEVICES} --arch=${KOKKOS_ARCHS} --compiler=${CXX} --cxxflags="${CXXFLAGS}"


#### Cuda and Serial backends, nvcc_wrapper compiler, Power8 and Volta sm_70 architectures, cuSPARSE TPL enabled
**script_for_generating_makefile.sh**

     KOKKOS_PATH=${HOME}/kokkos #path to kokkos source
     KOKKOSKERNELS_PATH=${HOME}/kokkos-kernels #path to kokkos source
     CXX=${KOKKOS_PATH}/bin/nvcc_wrapper
     KOKKOS_DEVICES="Cuda,Serial"
     KOKKOS_ARCHS="Power8,Volta70"
     KOKKOSKERNELS_TPLS="cusparse"

     ${KOKKOSKERNELS_PATH}/scripts/generate_makefile.bash --kokkoskernels-path=${KOKKOSKERNELS_PATH} --kokkos-path=${KOKKOS_PATH} --with-devices=${KOKKOS_DEVICES} --arch=${KOKKOS_ARCHS} --compiler=${CXX} --with-tpls=${KOKKOSKERNELS_TPLS}


#### OpenMP and Serial backends, Intel icpc compiler, Intel KNL architecture, MKL TPL enabled, various other options

**intel_mkl.sh**

     export MKL_PATH=${PATH_TO_MKL_LIBS}
     KOKKOS_PATH=${HOME}/kokkos #path to kokkos source
     KOKKOSKERNELS_PATH=${HOME}/kokkos-kernels #path to kokkos source
     KOKKOSKERNELS_SCALARS=double #the scalar types to instantiate
     KOKKOSKERNELS_LAYOUTS=LayoutLeft #the layout types to instantiate.
     KOKKOSKERNELS_ORDINALS=int #ordinal types to instantiate
     KOKKOSKERNELS_OFFSETS=int #offset types to instantiate
     CXX=icpc
     KOKKOSKERNELS_OPTIONS=eti-only #options for kokkoskernels  
     KOKKOS_DEVICES=OpenMP,Serial
     KOKKOS_ARCHS=KNL
     KOKKOSKERNELS_ENABLE_TPLS=mkl
     CXXFLAGS="-O3 -g -mkl" # Pass -mkl as a flag to cxxflags

     ${KOKKOSKERNELS_PATH}/scripts/generate_makefile.bash --kokkoskernels-path=${KOKKOSKERNELS_PATH} --with-scalars=${KOKKOSKERNELS_SCALARS} --with-ordinals=${KOKKOSKERNELS_ORDINALS} --with-offsets=${KOKKOSKERNELS_OFFSETS} --kokkos-path=${KOKKOS_PATH} --with-devices=${KOKKOS_DEVICES} --arch=${KOKKOS_ARCHS} --compiler=${CXX} --with-options=${KOKKOSKERNELS_OPTIONS}  --cxxflags="${CXXFLAGS}" --with-tpls=${KOKKOSKERNELS_ENABLE_TPLS}


## CMake build system:

The CMake system can be used through Trilinos, so first a clone or download of Trilinos needs to be attained from Github.

The path to the Trilinos source directory will be referred to as `TRILINOS_DIR` throughout the rest of this section.


### Required

  * CMake >= 3.10
  * BLAS, LAPACK (usually)
  * Compatible compiler and hardware
  * CUDA support currently requires UVM for most Trilinos packages (Kokkos and KokkosKernels do not have this requirement)


### Build instructions

  1. Create a build directory and cd there - the path to this directory will be referred to as `TRILINOS_BUILD_PATH`
     `mkdir $TRILINOS_BUILD_PATH/build`
     `cd $TRILINOS_BUILD_PATH/build`
  2. Call `cmake` with your desired configuration options (examples in the next section)
  3. Build and install Trilinos
     `make`
     `make install`
  4. The library will be available at `${TRILINOS_INSTALL_PATH}/lib`

### Samples of various configuration options with CMake

WARNING: For Trilinos builds with the Cuda backend and complex double enabled with ETI, the cmake option below may need to be set to avoid `Error 127` errors. `CMAKE_CXX_USE_RESPONSE_FILE_FOR_OBJECTS:BOOL=ON`. If this option is not set, a warning will be issued during configuration:

"The CMake option CMAKE_CXX_USE_RESPONSE_FILE_FOR_OBJECTS is either undefined or OFF. Please set CMAKE_CXX_USE_RESPONSE_FILE_FOR_OBJECTS:BOOL=ON when building with CUDA and complex double enabled."


#### OpenMP and Serial backends, g++ compiler, Intel Skylake architecture, no MPI

  ```sh
  cmake \
    -D CMAKE_INSTALL_PREFIX:PATH="${TRILINOS_INSTALL_PATH}" \
    -D Trilinos_ENABLE_OpenMP:BOOL=ON \
    -D Trilinos_ENABLE_KokkosKernels:BOOL=ON \
    -D Trilinos_ENABLE_Kokkos:BOOL=ON \
    -D Kokkos_ENABLE_OpenMP:BOOL=ON \
    -D Kokkos_ENABLE_Serial:BOOL=ON \
    -D KOKKOS_ARCH="SKX" \
    ${TRILINOS_DIR}    
  ```

#### Cuda and Serial backends, nvcc_wrapper as compiler, Intel Haswell and NVIDIA Pascal sm_60 architectures, no MPI

  ```sh
  export CXX=${TRILINOS_DIR}/packages/kokkos/bin/nvcc_wrapper
  # Set the flags below if using packages that require UVM
  export CUDA_LAUNCH_BLOCKING=1
  export CUDA_MANAGED_FORCE_DEVICE_ALLOC=1
  
  cmake \
    -D CMAKE_INSTALL_PREFIX:PATH="${TRILINOS_INSTALL_PATH}" \
    -D CMAKE_CXX_COMPILER:FILEPATH="`which ${CXX}`" \
    -D TPL_ENABLE_CUDA:BOOL=ON\
    -D Trilinos_ENABLE_KokkosKernels:BOOL=ON \
    -D Trilinos_ENABLE_Kokkos:BOOL=ON \
    -D Kokkos_ENABLE_Cuda:BOOL=ON \
    -D Kokkos_ENABLE_Cuda_UVM:BOOL=ON \
    -D Kokkos_ENABLE_Cuda_Lambda:BOOL=ON \
    -D KOKKOS_ARCH="HSW,Pascal60" \
    ${TRILINOS_DIR}    
  ```

#### Cuda and Serial backends, nvcc_wrapper as compiler, Intel Haswell and NVIDIA Pascal sm_60 architectures, MPI via OpenMPI

  ```sh
  export OMPI_CXX=${TRILINOS_DIR}/packages/kokkos/bin/nvcc_wrapper
  # Set the flags below if using packages that require UVM
  export CUDA_LAUNCH_BLOCKING=1
  export CUDA_MANAGED_FORCE_DEVICE_ALLOC=1
  
  cmake \
    -D CMAKE_INSTALL_PREFIX:PATH="${TRILINOS_INSTALL_PATH}" \
    -D CMAKE_CXX_COMPILER:FILEPATH="`which mpicxx`" \
    -D CMAKE_C_COMPILER:FILEPATH="`which mpicc`" \
    -D CMAKE_Fortran_COMPILER:FILEPATH="`which mpifort`" \
    -D TPL_ENABLE_MPI:BOOL=ON\
    -D TPL_ENABLE_CUDA:BOOL=ON\
    -D Trilinos_ENABLE_KokkosKernels:BOOL=ON \
    -D Trilinos_ENABLE_Kokkos:BOOL=ON \
    -D Kokkos_ENABLE_Cuda:BOOL=ON \
    -D Kokkos_ENABLE_Cuda_UVM:BOOL=ON \
    -D Kokkos_ENABLE_Cuda_Lambda:BOOL=ON \
    -D KOKKOS_ARCH="HSW,Pascal60" \
    ${TRILINOS_DIR}    
  ```


## Running tests:

First generate a makefile and install the kokkos-kernels via the earlier instructions on this wiki page.

### Unit tests

To run the unit tests, enter the `unit_test` directory of your build directory and build the tests:

```
cd $KOKKOSKERNELS_BUILD_PATH/build/unit_test
make -j
```

Note: It is assumed the kokkos-kernels library was installed already:

```
cd $KOKKOSKERNELS_BUILD_PATH/build
make install-lib -j
```

Run the executable for one of the enabled backends based on your configuration, for example if OpenMP is enabled:

`./KokkosKernels_UnitTest_OpenMP`

To run a specific test in the executable use the `--gtest_filter` flag:

`./KokkosKernels_UnitTest_OpenMP --gtest_filter=openmp.dot_double`

### Performance tests

To run the performance tests, enter the `perf_test` directory of your build directory and build the tests:

```
cd $KOKKOSKERNELS_BUILD_PATH/build/perf_test
make -j
```

Run the desired test without arguments to see command-line arguments that are required and optional
