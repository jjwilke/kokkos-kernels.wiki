# KokkosBlas::abs()

Header File: `KokkosBlas1_abs.hpp`

Usage: `KokkosBlas::abs(y,x);`

Computes for each value of `x(i)` or `x(i,j)` the absolute value, and assigns it to `y(i)` or `y(i,j)` respectively.

## Interface

```c++
template<class OutputVector, class InputVector>
void abs (const OutputVector& R, const InputVector& X);
```
### Parameters:

  * OutputVector: A rank-1 or rank-2 `Kokkos::View` with non-const data type.
  * InputVector: A rank-1 or rank-2 `Kokkos::View`

### Requirements:

  * `OutputVector::non_const_value_type == InputVector::non_const_value_type`
  * `R.rank == X.rank`
  * `R.extent(0) == X.extent(0)`
  * `R.extent(1) == X.extent(1)`

