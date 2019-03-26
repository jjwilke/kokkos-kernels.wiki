## Building Standalone Kokkos Kernels

* Clone the Kokkos and Kokkos Kernels repository from github

* Modify example/buildlib/compileKokkosKernelsSimple.sh or example/buildlib/compileKokkosKernels.sh for your environment and run it to generate the required makefiles.
     * KOKKOS_DEVICES can be as below. You can remove any backend that you don't need. If cuda backend is used, CXX compiler should point to ${KOKKOS_PATH}/bin/nvcc_wrapper. If you enable Cuda, a host space, either OpenMP or Serial should be enabled. KOKKOS_DEVICES=OpenMP,Serial,Cuda
     * For the best performance give the architecture flag to proper architecture. e.g. KNLs: KOKKOS_ARCHS=KNL, KOKKOS_ARCHS=HSW. If you compile for P100 GPUs with Power8 Processor, give both architectures. KOKKOS_ARCHS=Pascal60,Power8.
         * For the available architecture flags, run below command.
            %: scripts/generate_makefile.bash --help     

* Run "make build-test" to compile the tests.


## Building with Trilinos

* Clone Trilinos from github and follow the Trilinos directions to enable the KokkosKernel package.

### Comments for building Trilinos with Kokkoskernels

 * For Trilinos builds with the Cuda backend and complex double enabled with ETI, the cmake option below may need to be set to avoid Error 127 errors. CMAKE_CXX_USE_RESPONSE_FILE_FOR_OBJECTS:BOOL=ON. If this option is not set, a warning will be issued during configuration:

      "The CMake option CMAKE_CXX_USE_RESPONSE_FILE_FOR_OBJECTS is either undefined or OFF.  Please set CMAKE_CXX_USE_RESPONSE_FILE_FOR_OBJECTS:BOOL=ON when building with CUDA and complex double enabled."

