{#mathsupportlibrary}

# Math Support Library

Implementations of matrix, vector, and quaternion operations.

## Classes

| Name | Description |
|------|-------------|
| [`C3D_FVec`](#c3d_fvec) | Float vector. |
| [`C3D_Mtx`](#c3d_mtx) | Row-major 4x4 matrix. |
| [`C3D_FQuat`](#c3d_fquat-1) | Float quaternion. See [C3D_FVec](#c3d_fvec). |

## Macros

| Name | Description |
|------|-------------|
| [`M_TAU`](#m_tau)  | The one true circumference-to-radius ratio. See [http://tauday.com/tau-manifesto](http://tauday.com/tau-manifesto) |
| [`M_PI`](#m_pi)  |  |
| [`C3D_Angle`](#c3d_angle)  | Convert an angle from revolutions to radians. |
| [`C3D_AngleFromDegrees`](#c3d_anglefromdegrees)  | Convert an angle from degrees to radians. |
| [`C3D_AspectRatioTop`](#c3d_aspectratiotop)  | Aspect ratio for 3DS top screen. |
| [`C3D_AspectRatioBot`](#c3d_aspectratiobot)  | Aspect ratio for 3DS bottom screen. |

---

{#m_tau}

### M_TAU

```cpp
#define M_TAU (6.28318530717958647692528676655900576)
```

Defined in C:/devkitPro/libctru/include/c3d/maths.h:16

The one true circumference-to-radius ratio. See [http://tauday.com/tau-manifesto](http://tauday.com/tau-manifesto)

---

{#m_pi}

### M_PI

```cpp
#define M_PI (M_TAU/2)
```

Defined in C:/devkitPro/libctru/include/c3d/maths.h:20

---

{#c3d_angle}

### C3D_Angle

```cpp
#define C3D_Angle(_angle) ((_angle)*M_TAU)
```

Defined in C:/devkitPro/libctru/include/c3d/maths.h:28

Convert an angle from revolutions to radians.

#### Returns
Angle in radians

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `_angle` |  | Proportion of a full revolution |

---

{#c3d_anglefromdegrees}

### C3D_AngleFromDegrees

```cpp
#define C3D_AngleFromDegrees(_angle) ((_angle)*M_TAU/360.0f)
```

Defined in C:/devkitPro/libctru/include/c3d/maths.h:35

Convert an angle from degrees to radians.

#### Returns
Angle in radians

#### Referenced by

- [`Sprite::C2D_SpriteRotateDegrees`](doxy-Sprite.md#c2d_spriterotatedegrees)
- [`Sprite::C2D_SpriteSetRotationDegrees`](doxy-Sprite.md#c2d_spritesetrotationdegrees)
- [`Base::C2D_ViewRotateDegrees`](doxy-Base.md#c2d_viewrotatedegrees)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `_angle` |  | Angle in degrees |

---

{#c3d_aspectratiotop}

### C3D_AspectRatioTop

```cpp
#define C3D_AspectRatioTop (400.0f / 240.0f)
```

Defined in C:/devkitPro/libctru/include/c3d/maths.h:37

Aspect ratio for 3DS top screen.

---

{#c3d_aspectratiobot}

### C3D_AspectRatioBot

```cpp
#define C3D_AspectRatioBot (320.0f / 240.0f)
```

Defined in C:/devkitPro/libctru/include/c3d/maths.h:38

Aspect ratio for 3DS bottom screen.

## Typedefs

| Return | Name | Description |
|--------|------|-------------|
| [`C3D_FVec`](#c3d_fvec) | [`C3D_FQuat`](#c3d_fquat)  |  |

---

{#c3d_fquat}

### C3D_FQuat

```cpp
using C3D_FQuat = C3D_FVec
```

Type: [`C3D_FVec`](#c3d_fvec)

Defined in C:/devkitPro/libctru/include/c3d/types.h:70


## Class Definitions

{#c3d_fvec}

### C3D_FVec

```cpp
#include <types.h>
```

```cpp
struct C3D_FVec
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:36

Float vector.

Matches PICA layout

#### Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `struct C3D_FVec::@157136302324333322333361335326033335353226013153` | [`@337017134307340034157011000232032211201232044017`](#337017134307340034157011000232032211201232044017)  |  |
| `struct C3D_FVec::@066040377260207060063106327367133055354331060071` | [`@136373166271145102150210134131143202040242336314`](#136373166271145102150210134131143202040242336314)  |  |
| `float` | [`c`](#c)  | Raw access. |

---

{#337017134307340034157011000232032211201232044017}

##### @337017134307340034157011000232032211201232044017

```cpp
struct C3D_FVec::@157136302324333322333361335326033335353226013153 @337017134307340034157011000232032211201232044017
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:47

---

{#136373166271145102150210134131143202040242336314}

##### @136373166271145102150210134131143202040242336314

```cpp
struct C3D_FVec::@066040377260207060063106327367133055354331060071 @136373166271145102150210134131143202040242336314
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:58

---

{#c}

##### c

```cpp
float c[4]
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:63

Raw access.

{#struct__unnamed0__}

### [struct].__unnamed0__

```cpp
struct [struct].__unnamed0__
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:41

Vector access.

#### Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `float` | [`w`](#w)  | W-component. |
| `float` | [`z`](#z)  | Z-component. |
| `float` | [`y`](#y)  | Y-component. |
| `float` | [`x`](#x)  | X-component. |

---

{#w}

##### w

```cpp
float w
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:43

W-component.

---

{#z}

##### z

```cpp
float z
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:44

Z-component.

---

{#y}

##### y

```cpp
float y
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:45

Y-component.

---

{#x}

##### x

```cpp
float x
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:46

X-component.

{#struct__unnamed1__}

### [struct].__unnamed1__

```cpp
struct [struct].__unnamed1__
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:52

Quaternion access.

#### Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `float` | [`r`](#r)  | Real component. |
| `float` | [`k`](#k)  | K-component. |
| `float` | [`j`](#j)  | J-component. |
| `float` | [`i`](#i)  | I-component. |

---

{#r}

##### r

```cpp
float r
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:54

Real component.

---

{#k}

##### k

```cpp
float k
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:55

K-component.

---

{#j}

##### j

```cpp
float j
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:56

J-component.

---

{#i}

##### i

```cpp
float i
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:57

I-component.

{#c3d_mtx}

### C3D_Mtx

```cpp
#include <types.h>
```

```cpp
struct C3D_Mtx
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:76

Row-major 4x4 matrix.

#### Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`C3D_FVec`](#c3d_fvec) | [`r`](#r-1)  | Rows are vectors. |
| `float` | [`m`](#m)  | Raw access. |

---

{#r-1}

##### r

```cpp
C3D_FVec r[4]
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:78

Rows are vectors.

###### Referenced by

- `math_support::Mtx_Diagonal`

---

{#m}

##### m

```cpp
float m[4 *4]
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:79

Raw access.

###### Referenced by

- `math_support::Mtx_Add`
- `math_support::Mtx_Subtract`

{#c3d_fquat-1}

### C3D_FQuat

```cpp
#include <types.h>
```

```cpp
struct C3D_FQuat
```

Defined in C:/devkitPro/libctru/include/c3d/types.h:67

Float quaternion. See [C3D_FVec](#c3d_fvec).

