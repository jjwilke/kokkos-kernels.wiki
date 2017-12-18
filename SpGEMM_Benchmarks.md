### 1. Set up Kokkos

You can use the latest version of Kokkos. The experiments of the paper "Multi-threaded Sparse Matrix-Matrix Multiplication for Many-Core and GPU Architectures" uses kokkos-version: 2.04.04

```
mkdir $HOME/kokkoskernels_spgemm_benchmark
cd $HOME/kokkoskernels_spgemm_benchmark
git clone git@github.com:kokkos/kokkos.git
```

### 2. Get KokkosKernels

```
cd $HOME/kokkoskernels_spgemm_benchmark
git clone git@github.com:mndevec/kokkos-kernels.git 
```

Currently KokkosKernels-spgemm updates are not on the master branch yet (12/20/2017). 
Checkout the develop branch.

```
cd $HOME/kokkoskernels_spgemm_benchmark/kokkos-kernels
git checkout spgemm_hash_promotion
```

### 3. Update the compileKokkosKernels.sh located at example/buildlib.
```
cd $HOME/kokkoskernels_spgemm_benchmark/kokkos-kernels/example/buildlib
vi compileKokkosKernels.sh
```

#### KNLs
Below is the example of compileKokkosKernels.sh for KNLs. 
```
KOKKOS_PATH=${HOME}/kokkoskernels_spgemm_benchmark/kokkos #path to kokkos source
KOKKOSKERNELS_SCALARS='double' #we only need double
KOKKOSKERNELS_LAYOUTS=LayoutLeft #the layout types to instantiate.
KOKKOSKERNELS_ORDINALS=int #ordinal types to instantiate
KOKKOSKERNELS_OFFSETS=int #offset types to instantiate
KOKKOSKERNELS_PATH=${HOME}/kokkoskernels_spgemm_benchmark/kokkos-kernels #path to kokkos-kernels top directory.
KOKKOSKERNELS_OPTIONS=eti-only #options for kokkoskernels  
CXXFLAGS="-Wall -pedantic -Werror -O3 -g -Wshadow -Wsign-compare -Wignored-qualifiers -Wempty-body -Wclobbered -Wuninitialized"
CXX=icpc
KOKKOS_DEVICES=OpenMP #we only need openmp execution space.
KOKKOS_ARCHS=KNL        #!!!!!!!!!!!!!!!!!!specify the architecture for compilation!!!!!!!!!!!!!!!!!!!
KOKKOSKERNELS_TPLS=mkl #if you want to be able to run mkl functionalities as well. otherwise place "".

../../scripts/generate_makefile.bash --kokkoskernels-path=${KOKKOSKERNELS_PATH} --with-scalars=${KOKKOSKERNELS_SCALARS} --with-ordinals=${KOKKOSKERNELS_ORDINALS} --with-offsets=${KOKKOSKERNELS_OFFSETS} --kokkos-path=${KOKKOS_PATH} --with-devices=${KOKKOS_DEVICES} --arch=${KOKKOS_ARCHS} --compiler=${CXX} --with-options=${KOKKOSKERNELS_OPTIONS}  --cxxflags="${CXXFLAGS}" --with-tpls=${KOKKOSKERNELS_TPLS}
```

Set the compiler. If you use mkl, export the mkl path. 
```
module load intel/compilers/18.0.128
export MKL_PATH=/home/projects/x86-64-knl/intel/beta/pstudio/2018-B1/compilers_and_libraries_2018.0.061/linux/mkl/
```

### 4. Compile KokkosKernels.
```
cd $HOME/kokkoskernels_spgemm_benchmark/kokkos-kernels/example/buildlib
./compileKokkosKernels.sh
make build-test -j
```
### 5- Running Benchmarks. 

####KNL-Cache mode:
Allocate the node using appropriate scheduling command.

Set the environment variables, go to the executables folder. Download a UFL sparse matrix. we are showing on audikw_1 in this example. Each is run 6 times, first one is all discarded as warm-up run.

```
export OMP_PROC_BIND=spread 
export OMP_PLACES=threads
cd $HOME/kokkoskernels_spgemm_benchmark/kokkos-kernels/example/buildlib/perf_test
```
##### Running default algorithm KKSPGEMM
```
bash-4.2$ OMP_NUM_THREADS=64 ./KokkosSparse_spgemm.exe openmp 64 amtx  audikw_1.bin 
B is not provided. Multiplying AxA.
Kokkos::OpenMP thread_pool_topology[ 1 x 64 x 1 ]
Using A matrix for B as well
mm_time:2.48323 symbolic_time:0.32976 numeric_time:2.15347
mm_time:2.47841 symbolic_time:0.323874 numeric_time:2.15454
mm_time:2.47767 symbolic_time:0.322463 numeric_time:2.15521
mm_time:2.47479 symbolic_time:0.322538 numeric_time:2.15225
mm_time:2.47393 symbolic_time:0.322712 numeric_time:2.15122
mm_time:2.47576 symbolic_time:0.322544 numeric_time:2.15321

bash-4.2$ OMP_NUM_THREADS=128 ./KokkosSparse_spgemm.exe openmp 128 amtx  audikw_1.bin 
B is not provided. Multiplying AxA.
Kokkos::OpenMP thread_pool_topology[ 1 x 128 x 1 ]
Using A matrix for B as well
mm_time:1.64479 symbolic_time:0.233492 numeric_time:1.4113
mm_time:1.63626 symbolic_time:0.224721 numeric_time:1.41153
mm_time:1.63774 symbolic_time:0.219968 numeric_time:1.41777
mm_time:1.6355 symbolic_time:0.2215 numeric_time:1.414
mm_time:1.63402 symbolic_time:0.221733 numeric_time:1.41229
mm_time:1.63453 symbolic_time:0.219877 numeric_time:1.41465

bash-4.2$ OMP_NUM_THREADS=256 ./KokkosSparse_spgemm.exe openmp 256 amtx  audikw_1.bin 
B is not provided. Multiplying AxA.
Kokkos::OpenMP thread_pool_topology[ 1 x 256 x 1 ]
Using A matrix for B as well
mm_time:2.2656 symbolic_time:0.249493 numeric_time:2.0161
mm_time:2.20926 symbolic_time:0.251881 numeric_time:1.95738
mm_time:2.17985 symbolic_time:0.2304 numeric_time:1.94945
mm_time:2.18012 symbolic_time:0.230811 numeric_time:1.94931
mm_time:2.18694 symbolic_time:0.243538 numeric_time:1.9434
mm_time:2.1747 symbolic_time:0.232168 numeric_time:1.94253

```

##### Running default algorithm KKMEM

OMP_NUM_THREADS=64 ./KokkosSparse_spgemm.exe openmp 64 amtx ldoor.bin algorithm kkmem repeat 6
B is not provided. Multiplying AxA.
Kokkos::OpenMP thread_pool_topology[ 1 x 64 x 1 ]
Using A matrix for B as well
mm_time:0.740004 symbolic_time:0.138378 numeric_time:0.601626
mm_time:0.741318 symbolic_time:0.139537 numeric_time:0.601781
mm_time:0.742729 symbolic_time:0.14073 numeric_time:0.601999
mm_time:0.74107 symbolic_time:0.139425 numeric_time:0.601645
mm_time:0.741104 symbolic_time:0.13912 numeric_time:0.601984
mm_time:0.742146 symbolic_time:0.140566 numeric_time:0.60158

bash-4.2$ OMP_NUM_THREADS=128 ./KokkosSparse_spgemm.exe openmp 128 amtx ldoor.bin algorithm kkmem repeat 6
B is not provided. Multiplying AxA.
Kokkos::OpenMP thread_pool_topology[ 1 x 128 x 1 ]
Using A matrix for B as well
mm_time:0.470687 symbolic_time:0.0974 numeric_time:0.373287
mm_time:0.470623 symbolic_time:0.096627 numeric_time:0.373996
mm_time:0.473221 symbolic_time:0.10031 numeric_time:0.372911
mm_time:0.473129 symbolic_time:0.099046 numeric_time:0.374083
mm_time:0.472401 symbolic_time:0.098429 numeric_time:0.373972
mm_time:0.473048 symbolic_time:0.099347 numeric_time:0.373701

OMP_NUM_THREADS=256 ./KokkosSparse_spgemm.exe openmp 256 amtx ldoor.bin algorithm kkmem repeat 6
B is not provided. Multiplying AxA.
Kokkos::OpenMP thread_pool_topology[ 1 x 256 x 1 ]
Using A matrix for B as well
mm_time:0.414201 symbolic_time:0.092578 numeric_time:0.321623
mm_time:0.410389 symbolic_time:0.088085 numeric_time:0.322304
mm_time:0.417576 symbolic_time:0.09293 numeric_time:0.324646
mm_time:0.416022 symbolic_time:0.093446 numeric_time:0.322576
mm_time:0.422202 symbolic_time:0.095978 numeric_time:0.326224
mm_time:0.416022 symbolic_time:0.093031 numeric_time:0.322991
```


