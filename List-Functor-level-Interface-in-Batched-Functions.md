# BLAS and LAPACK Functions

## Copy
Performs ``B=A`` or ``B=A^T``. ``A`` dimensions should be less or equal to ``B`` dimensions. 

### Headers 
```
KokkosBatched_Copy_Decl.hpp
KokkosBatched_Copy_Impl.hpp
```

### Interface
```
/// [template]MemberType: member type derived from a team policy
/// [template]TransType: transpose of A; Trans::NoTranspose, Trans::Transpose
/// [in]A: 1d or 2d view  
/// [out]B: 1d or 2d view
int SerialCopy<TransType>::invoke(const AViewType &A, const BViewType &B);
int TeamCopy<MemberType,TransType>::invoke(const MemberType &member,
                                           const AViewType &A, const BViewType &B);

```

## Scale
Performs ``A = alpha A``.

### Headers 
```
KokkosBatched_Scale_Decl.hpp
KokkosBatched_Scale_Impl.hpp
```

### Interface
```
/// [template]MemberType: member type derived from a team policy
/// [in]alpha: scalar value 
/// [in/out]A: 1d or 2d view
int SerialScale::invoke(const ScalarType alpha, const AViewType &A);
int TeamScale::invoke(const MemberType &member,
                      const ScalarType alpha, const AViewType &A);

```

## Set
Performs ``A = alpha``.

### Headers 
```
KokkosBatched_Set_Decl.hpp
KokkosBatched_Set_Impl.hpp
```

### Interface
```
/// [template]MemberType: member type derived from a team policy
/// [in]alpha: scalar value 
/// [out]A: 1d or 2d view
int SerialSet::invoke(const ScalarType alpha, const AViewType &A);
int TeamSet::invoke(const MemberType &member,
                    const ScalarType alpha, const AViewType &A);
```

## Gemv
Performs ``y = beta y + alpha A x`` or ``y^T = beta y^T + alpha A^T b ^t``.

### Headers 
```
KokkosBatched_Gemv_Decl.hpp
KokkosBatched_Gemv_Serial_Impl.hpp
KokkosBatched_Gemv_Team_Impl.hpp
```

### Interface
```
/// [template]MemberType: member type derived from a team policy
/// [template]TransType: transpose of A; Trans::NoTranspose, Trans::Transpose
/// [template]AlgoType: Unblocked, Blocked, CompatMKL
/// [in]alpha: scalar value
/// [in]A: 2d view
/// [in]x: 1d view
/// [in]beta: scalar value
/// [in/out]y: 1d view
int SerialGemv<TransType,AlgoType>
    ::invoke(const ScalarType alpha, const AViewType &A, const xViewType &x,
             const ScalarType beta, const yViewType &y); 
int TeamGemv<MemberType,TransType,AlgoType>
    ::invoke(const MemberType &member,
             const ScalarType alpha, const AViewType &A, const xViewType &x,
             const ScalarType beta, const yViewType &y); 
```

## Trsv
## Gemm
## LU
## Trsm
## SIMD
## Utils
