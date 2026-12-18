{#dvle_constentry_s}

# DVLE_constEntry_s

```cpp
#include <shbin.h>
```

```cpp
struct DVLE_constEntry_s
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:52

DVLE constant entry data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`type`](#type-12)  | Constant type. See [DVLE_constantType](api.md#dvle_constanttype). |
| [`u16`](api.md#u16) | [`id`](#id-3)  | Constant ID. |
| [`u32`](api.md#u32) | [`data`](#data-10)  | Constant data. |

---

{#type-12}

### type

```cpp
u16 type
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:53

Constant type. See [DVLE_constantType](api.md#dvle_constanttype).

---

{#id-3}

### id

```cpp
u16 id
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:54

Constant ID.

---

{#data-10}

### data

```cpp
u32 data[4]
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:55

Constant data.

