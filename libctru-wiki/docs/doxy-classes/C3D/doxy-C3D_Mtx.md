{#c3d_mtx}

# C3D_Mtx

```cpp
#include <types.h>
```

```cpp
struct C3D_Mtx
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:76

Row-major 4x4 matrix.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`C3D_FVec`](doxy-C3D_FVec.md#c3d_fvec) | [`r`](#r)  | Rows are vectors. |
| `float` | [`m`](#m)  | Raw access. |

---

{#r}

### r

```cpp
C3D_FVec r[4]
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:78

Rows are vectors.

#### Referenced by

- `math_support::Mtx_Diagonal`

---

{#m}

### m

```cpp
float m[4 *4]
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:79

Raw access.

#### Referenced by

- `math_support::Mtx_Add`
- `math_support::Mtx_Subtract`

