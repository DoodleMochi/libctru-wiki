{#tag_cwdh_s}

# tag_CWDH_s

```cpp
#include <font.h>
```

```cpp
struct tag_CWDH_s
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:43

Font character width information block structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`startIndex`](#startindex)  | First Unicode codepoint the block applies to. |
| [`u16`](api.md#u16) | [`endIndex`](#endindex)  | Last Unicode codepoint the block applies to. |
| `CWDH_s` * | [`next`](#next-1)  | Pointer to the next block. |
| [`charWidthInfo_s`](doxy-charWidthInfo_s.md#charwidthinfo_s) | [`widths`](#widths)  | Table of character width information structures. |

---

{#startindex}

### startIndex

```cpp
u16 startIndex
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:45

First Unicode codepoint the block applies to.

---

{#endindex}

### endIndex

```cpp
u16 endIndex
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:46

Last Unicode codepoint the block applies to.

---

{#next-1}

### next

```cpp
CWDH_s * next
```

Type: `CWDH_s` *

Defined in C:/devkitPro/libctru/include/3ds/font.h:47

Pointer to the next block.

---

{#widths}

### widths

```cpp
charWidthInfo_s widths[0]
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:49

Table of character width information structures.

