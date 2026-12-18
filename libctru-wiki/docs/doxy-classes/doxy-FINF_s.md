{#finf_s}

# FINF_s

```cpp
#include <font.h>
```

```cpp
struct FINF_s
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:91

Font information structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`signature`](#signature-1)  | Signature (FINF). |
| [`u32`](api.md#u32) | [`sectionSize`](#sectionsize)  | Section size. |
| [`u8`](api.md#u8) | [`fontType`](#fonttype)  | Font type. |
| [`u8`](api.md#u8) | [`lineFeed`](#linefeed)  | Line feed vertical distance. |
| [`u16`](api.md#u16) | [`alterCharIndex`](#altercharindex)  | Glyph index of the replacement character. |
| [`charWidthInfo_s`](doxy-charWidthInfo_s.md#charwidthinfo_s) | [`defaultWidth`](#defaultwidth)  | Default character width information. |
| [`u8`](api.md#u8) | [`encoding`](#encoding)  | Font encoding (?). |
| [`TGLP_s`](doxy-TGLP_s.md#tglp_s) * | [`tglp`](#tglp)  | Pointer to texture sheet information. |
| `CWDH_s` * | [`cwdh`](#cwdh)  | Pointer to the first character width information block. |
| `CMAP_s` * | [`cmap`](#cmap)  | Pointer to the first character map. |
| [`u8`](api.md#u8) | [`height`](#height-1)  | Font height. |
| [`u8`](api.md#u8) | [`width`](#width-2)  | Font width. |
| [`u8`](api.md#u8) | [`ascent`](#ascent)  | Font ascent. |
| [`u8`](api.md#u8) | [`padding`](#padding-1)  |  |

---

{#signature-1}

### signature

```cpp
u32 signature
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:93

Signature (FINF).

---

{#sectionsize}

### sectionSize

```cpp
u32 sectionSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:94

Section size.

---

{#fonttype}

### fontType

```cpp
u8 fontType
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:96

Font type.

---

{#linefeed}

### lineFeed

```cpp
u8 lineFeed
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:97

Line feed vertical distance.

---

{#altercharindex}

### alterCharIndex

```cpp
u16 alterCharIndex
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:98

Glyph index of the replacement character.

---

{#defaultwidth}

### defaultWidth

```cpp
charWidthInfo_s defaultWidth
```

Type: [`charWidthInfo_s`](doxy-charWidthInfo_s.md#charwidthinfo_s)

Defined in C:/devkitPro/libctru/include/3ds/font.h:99

Default character width information.

---

{#encoding}

### encoding

```cpp
u8 encoding
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:100

Font encoding (?).

---

{#tglp}

### tglp

```cpp
TGLP_s * tglp
```

Type: [`TGLP_s`](doxy-TGLP_s.md#tglp_s) *

Defined in C:/devkitPro/libctru/include/3ds/font.h:102

Pointer to texture sheet information.

#### Referenced by

- `3ds/font.h::fontGetGlyphInfo`

---

{#cwdh}

### cwdh

```cpp
CWDH_s * cwdh
```

Type: `CWDH_s` *

Defined in C:/devkitPro/libctru/include/3ds/font.h:103

Pointer to the first character width information block.

---

{#cmap}

### cmap

```cpp
CMAP_s * cmap
```

Type: `CMAP_s` *

Defined in C:/devkitPro/libctru/include/3ds/font.h:104

Pointer to the first character map.

---

{#height-1}

### height

```cpp
u8 height
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:106

Font height.

---

{#width-2}

### width

```cpp
u8 width
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:107

Font width.

---

{#ascent}

### ascent

```cpp
u8 ascent
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:108

Font ascent.

---

{#padding-1}

### padding

```cpp
u8 padding
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:109

