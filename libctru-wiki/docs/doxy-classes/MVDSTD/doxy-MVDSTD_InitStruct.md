{#mvdstd_initstruct}

# MVDSTD_InitStruct

```cpp
#include <mvd.h>
```

```cpp
struct MVDSTD_InitStruct
```

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:115

This can be used to override the default input values for MVDSTD commands during initialization with video-processing. The default for these fields are all-zero, except for cmd1b_inval which is 1. See also here: [https://www.3dbrew.org/wiki/MVD_Services](https://www.3dbrew.org/wiki/MVD_Services).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s8`](../api.md#s8) | [`cmd5_inval0`](#cmd5_inval0)  |  |
| [`s8`](../api.md#s8) | [`cmd5_inval1`](#cmd5_inval1)  |  |
| [`s8`](../api.md#s8) | [`cmd5_inval2`](#cmd5_inval2)  |  |
| [`u32`](../api.md#u32) | [`cmd5_inval3`](#cmd5_inval3)  |  |
| [`u8`](../api.md#u8) | [`cmd1b_inval`](#cmd1b_inval)  |  |

---

{#cmd5_inval0}

### cmd5_inval0

```cpp
s8 cmd5_inval0
```

Type: [`s8`](../api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:116

---

{#cmd5_inval1}

### cmd5_inval1

```cpp
s8 cmd5_inval1
```

Type: [`s8`](../api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:116

---

{#cmd5_inval2}

### cmd5_inval2

```cpp
s8 cmd5_inval2
```

Type: [`s8`](../api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:116

---

{#cmd5_inval3}

### cmd5_inval3

```cpp
u32 cmd5_inval3
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:117

---

{#cmd1b_inval}

### cmd1b_inval

```cpp
u8 cmd1b_inval
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:119

