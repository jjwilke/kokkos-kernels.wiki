# BLAS 1 Kernels

Functions in this category are the equivalent of standard BLAS-1 type functions. In addition to taking `Kokkos::View` instead of raw pointers, these functions are also able to operate on multi-vectors, that is 2D-objects, where the second dimension is treated as a vector id, and the 1D BLAS operations are applied to each vector respectively. 

## Functions: 
* [[abs|BLAS-1::abs]] Element wise absolute value.
* [[axpy|BLAS-1::axpy]] Vector addition `y = y + alpha * x`
* [[axpby|BLAS-1::axpby]] Vector addition `y = beta * y + alpha * x`
* [[dot|BLAS-1::dot]] Inner product.
* [[fill|BLAS-1::fill]] Setting each element of a vector. `x[i] = alpha`
* [[mult|BLAS-1::mult]] Elememt wise multiplication of two vectors `y[i] = beta * y[i] + alpha * a[i] * x[i]`
* [[nrm1|BLAS-1::nrm1]] 1-Norm of a vector.
* [[nrm2|BLAS-1::nrm2]] 2-Norm of a vector.
* [[nrm2_squared|BLAS-1::nrm2_squared]] Square of a 2-Norm of a vector.
* [[nrm2w|BLAS-1::nrm2w]] Weighted 2-Norm of a vector.
* [[nrm2w_squared|BLAS-1::nrm2w_squared]] Square of a weighted 2-Norm of a vector.
* [[nrm_inf|BLAS-1::nrm_inf]] Inf-Norm of a vector.
* [[reciprocal|BLAS-1::reciprocal]] Element wise reciprocal of a vector. `y[i] = 1/x[i]`
* [[scal|BLAS-1::scal]] Element wise multiplication of a vector with a scalar. `y = alpha * x`
* [[sum|BLAS-1::sum]] Sum of all elements in a vector.
* [[update|BLAS-1::update]] Vector addition `z = gamma * z + alpha * x + beta * y`

# BLAS 2 Kernels

Functions in this category are the equivalent of standard BLAS-2 type functions.

## Functions: 
* [[gemv|BLAS-2::gemv]] Matrix Vector Multiplication `y = beta * y + alpha * A * x`


# BLAS 3 Kernels

Functions in this category are the equivalent of standard BLAS-3 type functions.

## Functions: 
* [[gemm|BLAS-3::gemm]] Matrix Matrix Multiplication `C = gamma * C + alpha * A * B`


# TPL Support for BLAS functions using cuBLAS

KokkosKernels allows calling cuBLAS functions through KokkosKernels interfaces. The current supported functions are:
* [[axpy|BLAS-1::axpy]] Vector addition `y = y + alpha * x`
* [[axpby|BLAS-1::axpby]] Vector addition `y = beta * y + alpha * x`
  * Equivalent cuBLAS functions: `cublasSaxpy`,`cublasDaxpy`, `cublasCaxpy`, `cublasZaxpy`
* [[dot|BLAS-1::dot]] Inner product.
  * Equivalent cuBLAS functions: `cublasSdot`, `cublasDdot`, `cublasCdotu`, `cublasZdotu`
* [[nrm1|BLAS-1::nrm1]] 1-Norm of a vector.
  * Equivalent cuBLAS functions: `cublasSasum`, `cublasDasum`, `cublasScasum`, `cublasDzasum`
* [[nrm2|BLAS-1::nrm2]] 2-Norm of a vector.
  * Equivalent cuBLAS functions: `cublasSnrm2`, `cublasDnrm2`, `cublasScnrm2`, `cublasDznrm2`
* [[nrm_inf|BLAS-1::nrm_inf]] Inf-Norm of a vector.
  * Equivalent cuBLAS functions: ` cublasIsamax`, `cublasIdamax`,`cublasIcamax`,`cublasIzamax`
* [[scal|BLAS-1::scal]] Element wise multiplication of a vector with a scalar. `y = alpha * x`
  * Equivalent cuBLAS functions: `cublasSscal`, `cublasDscal`, `cublasCscal`, `cublasZscal`
* [[gemv|BLAS-2::gemv]] Matrix Vector Multiplication `y = beta * y + alpha * A * x`
  * Equivalent cuBLAS functions: `cublasSgemv`, `cublasDgemv`, `cublasCgemv`, `cublasZgemv`
* [[gemm|BLAS-3::gemm]] Matrix Matrix Multiplication `C = gamma * C + alpha * A * B`
  * Equivalent cuBLAS functions: `cublasSgemm`, `cublasDgemm`, `cublasCgemm`, `cublasZgemm`

Usage: Enable the use of TPL cuBLAS by adding `KOKKOSKERNELS_ENABLE_TPLS=cublas` in the Makefile.
