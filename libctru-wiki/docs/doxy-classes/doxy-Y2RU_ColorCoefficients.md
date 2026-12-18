{#y2ru_colorcoefficients}

# Y2RU_ColorCoefficients

```cpp
#include <y2r.h>
```

```cpp
struct Y2RU_ColorCoefficients
```

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:69

Coefficients of the YUV->RGB conversion formula.

A set of coefficients configuring the RGB to YUV conversion. Coefficients 0-4 are unsigned 2.8 fixed pointer numbers representing entries on the conversion matrix, while coefficient 5-7 are signed 11.5 fixed point numbers added as offsets to the RGB result.

The overall conversion process formula is: 
```cpp
R = trunc((rgb_Y * Y           + r_V * V) + 0.75 + r_offset)
G = trunc((rgb_Y * Y - g_U * U - g_V * V) + 0.75 + g_offset)
B = trunc((rgb_Y * Y + b_U * U          ) + 0.75 + b_offset)
```

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`rgb_Y`](#rgb_y)  | RGB per unit Y. |
| [`u16`](api.md#u16) | [`r_V`](#r_v)  | Red per unit V. |
| [`u16`](api.md#u16) | [`g_V`](#g_v)  | Green per unit V. |
| [`u16`](api.md#u16) | [`g_U`](#g_u)  | Green per unit U. |
| [`u16`](api.md#u16) | [`b_U`](#b_u)  | Blue per unit U. |
| [`u16`](api.md#u16) | [`r_offset`](#r_offset)  | Red offset. |
| [`u16`](api.md#u16) | [`g_offset`](#g_offset)  | Green offset. |
| [`u16`](api.md#u16) | [`b_offset`](#b_offset)  | Blue offset. |

---

{#rgb_y}

### rgb_Y

```cpp
u16 rgb_Y
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:71

RGB per unit Y.

---

{#r_v}

### r_V

```cpp
u16 r_V
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:72

Red per unit V.

---

{#g_v}

### g_V

```cpp
u16 g_V
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:73

Green per unit V.

---

{#g_u}

### g_U

```cpp
u16 g_U
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:74

Green per unit U.

---

{#b_u}

### b_U

```cpp
u16 b_U
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:75

Blue per unit U.

---

{#r_offset}

### r_offset

```cpp
u16 r_offset
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:76

Red offset.

---

{#g_offset}

### g_offset

```cpp
u16 g_offset
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:77

Green offset.

---

{#b_offset}

### b_offset

```cpp
u16 b_offset
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:78

Blue offset.

