# KokkosSparse::Experimental::spmv_struct()

Header File: `KokkosSparse_spmv.hpp`

Usage: `KokkosSparse::Experimental::spmv_struct(mode,stencil,structure,alpha,A,x,beta,y);`

Computes the product for matrix `A` and vector `x(:)` or each `x(:,j)` the absolute value, and assigns it to `y(:)` or `y(:,j)` respectively using a structured algorithm that leverages the knowledge of the mesh parameters stored in `structure` and the knowledge of the stencil type specified in `stencil`.

## Example code