{#dvle_outentry_s}

# DVLE_outEntry_s

```cpp
#include <shbin.h>
```

```cpp
struct DVLE_outEntry_s
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:59

DVLE output entry data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`type`](#type-10)  | Output type. See [DVLE_outputAttribute_t](api.md#dvle_outputattribute_t). |
| [`u16`](api.md#u16) | [`regID`](#regid)  | Output register ID. |
| [`u8`](api.md#u8) | [`mask`](#mask)  | Output mask. |
| [`u8`](api.md#u8) | [`unk`](#unk)  | Unknown. |

---

{#type-10}

### type

```cpp
u16 type
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:60

Output type. See [DVLE_outputAttribute_t](api.md#dvle_outputattribute_t).

---

{#regid}

### regID

```cpp
u16 regID
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:61

Output register ID.

---

{#mask}

### mask

```cpp
u8 mask
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:62

Output mask.

---

{#unk}

### unk

```cpp
u8 unk[3]
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:63

Unknown.

