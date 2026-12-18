{#tag_cmap_s}

# tag_CMAP_s

```cpp
#include <font.h>
```

```cpp
struct tag_CMAP_s
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:64

Font character map structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`codeBegin`](#codebegin)  | First Unicode codepoint the block applies to. |
| [`u16`](api.md#u16) | [`codeEnd`](#codeend)  | Last Unicode codepoint the block applies to. |
| [`u16`](api.md#u16) | [`mappingMethod`](#mappingmethod)  | Mapping method. |
| [`u16`](api.md#u16) | [`reserved`](#reserved-3)  |  |
| `CMAP_s` * | [`next`](#next)  | Pointer to the next map. |
| `union tag_CMAP_s::@070243251146116214072014271042031121114333120055` | [`@023071052246334077274324233123245124161246352057`](#023071052246334077274324233123245124161246352057)  |  |

---

{#codebegin}

### codeBegin

```cpp
u16 codeBegin
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:66

First Unicode codepoint the block applies to.

---

{#codeend}

### codeEnd

```cpp
u16 codeEnd
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:67

Last Unicode codepoint the block applies to.

---

{#mappingmethod}

### mappingMethod

```cpp
u16 mappingMethod
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:68

Mapping method.

---

{#reserved-3}

### reserved

```cpp
u16 reserved
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:69

---

{#next}

### next

```cpp
CMAP_s * next
```

Type: `CMAP_s` *

Defined in C:/devkitPro/libctru/include/3ds/font.h:70

Pointer to the next map.

---

{#023071052246334077274324233123245124161246352057}

### @023071052246334077274324233123245124161246352057

```cpp
union tag_CMAP_s::@070243251146116214072014271042031121114333120055 @023071052246334077274324233123245124161246352057
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:87

