{#tglp_s}

# TGLP_s

```cpp
#include <font.h>
```

```cpp
struct TGLP_s
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:20

Font texture sheet information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`cellWidth`](#cellwidth)  | Width of a glyph cell. |
| [`u8`](api.md#u8) | [`cellHeight`](#cellheight)  | Height of a glyph cell. |
| [`u8`](api.md#u8) | [`baselinePos`](#baselinepos)  | Vertical position of the baseline. |
| [`u8`](api.md#u8) | [`maxCharWidth`](#maxcharwidth)  | Maximum character width. |
| [`u32`](api.md#u32) | [`sheetSize`](#sheetsize)  | Size in bytes of a texture sheet. |
| [`u16`](api.md#u16) | [`nSheets`](#nsheets)  | Number of texture sheets. |
| [`u16`](api.md#u16) | [`sheetFmt`](#sheetfmt)  | GPU texture format ([GPU_TEXCOLOR](api.md#gpu_texcolor)). |
| [`u16`](api.md#u16) | [`nRows`](#nrows)  | Number of glyphs per row per sheet. |
| [`u16`](api.md#u16) | [`nLines`](#nlines)  | Number of glyph rows per sheet. |
| [`u16`](api.md#u16) | [`sheetWidth`](#sheetwidth)  | Texture sheet width. |
| [`u16`](api.md#u16) | [`sheetHeight`](#sheetheight)  | Texture sheet height. |
| [`u8`](api.md#u8) * | [`sheetData`](#sheetdata)  | Pointer to texture sheet data. |

---

{#cellwidth}

### cellWidth

```cpp
u8 cellWidth
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:22

Width of a glyph cell.

---

{#cellheight}

### cellHeight

```cpp
u8 cellHeight
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:23

Height of a glyph cell.

---

{#baselinepos}

### baselinePos

```cpp
u8 baselinePos
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:24

Vertical position of the baseline.

---

{#maxcharwidth}

### maxCharWidth

```cpp
u8 maxCharWidth
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/font.h:25

Maximum character width.

---

{#sheetsize}

### sheetSize

```cpp
u32 sheetSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:27

Size in bytes of a texture sheet.

#### Referenced by

- `3ds/font.h::fontGetGlyphSheetTex`

---

{#nsheets}

### nSheets

```cpp
u16 nSheets
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:28

Number of texture sheets.

---

{#sheetfmt}

### sheetFmt

```cpp
u16 sheetFmt
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:29

GPU texture format ([GPU_TEXCOLOR](api.md#gpu_texcolor)).

---

{#nrows}

### nRows

```cpp
u16 nRows
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:31

Number of glyphs per row per sheet.

---

{#nlines}

### nLines

```cpp
u16 nLines
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:32

Number of glyph rows per sheet.

---

{#sheetwidth}

### sheetWidth

```cpp
u16 sheetWidth
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:34

Texture sheet width.

---

{#sheetheight}

### sheetHeight

```cpp
u16 sheetHeight
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:35

Texture sheet height.

---

{#sheetdata}

### sheetData

```cpp
u8 * sheetData
```

Type: [`u8`](api.md#u8) *

Defined in C:/devkitPro/libctru/include/3ds/font.h:36

Pointer to texture sheet data.

#### Referenced by

- `3ds/font.h::fontGetGlyphSheetTex`

