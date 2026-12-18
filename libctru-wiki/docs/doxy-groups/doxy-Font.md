{#fontfunctions}

# Font functions

## Functions

| Return | Name | Description |
|--------|------|-------------|
| `C2D_Font` | [`C2D_FontLoad`](#c2d_fontload)  | Load a font from a file. |
| `C2D_Font` | [`C2D_FontLoadFromMem`](#c2d_fontloadfrommem)  | Load a font from memory. |
| `C2D_Font` | [`C2D_FontLoadFromFD`](#c2d_fontloadfromfd)  | Load a font from file descriptor. |
| `C2D_Font` | [`C2D_FontLoadFromHandle`](#c2d_fontloadfromhandle)  | Load font from stdio file handle. |
| `C2D_Font` | [`C2D_FontLoadSystem`](#c2d_fontloadsystem)  | Load corresponding font from system archive. |
| `void` | [`C2D_FontFree`](#c2d_fontfree)  | Free a font. |
| `void` | [`C2D_FontSetFilter`](#c2d_fontsetfilter)  | Set a font's texture filter. |
| `int` | [`C2D_FontGlyphIndexFromCodePoint`](#c2d_fontglyphindexfromcodepoint)  | Find the glyph index of a codepoint, or returns the default. |
| [`charWidthInfo_s`](api.md#charwidthinfo_s) * | [`C2D_FontGetCharWidthInfo`](#c2d_fontgetcharwidthinfo)  | Get character width info for a given index. |
| `void` | [`C2D_FontCalcGlyphPos`](#c2d_fontcalcglyphpos)  | Calculate glyph position of given index. |
| [`FINF_s`](api.md#finf_s) * | [`C2D_FontGetInfo`](#c2d_fontgetinfo)  | Get the font info structure associated with the font. |

---

{#c2d_fontload}

### C2D_FontLoad

```cpp
C2D_Font C2D_FontLoad(const char * filename)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:20

Load a font from a file.

#### Returns
Font handle

#### Referenced by

- [`Font::C2D_FontLoad`](#c2d_fontload)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `filename` | `const char *` | Name of the font file (.bcfnt) |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_fontloadfrommem}

### C2D_FontLoadFromMem

```cpp
C2D_Font C2D_FontLoadFromMem(const void * data, size_t size)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:28

Load a font from memory.

#### Returns
Font handle

#### Referenced by

- [`Font::C2D_FontLoadFromMem`](#c2d_fontloadfrommem)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `data` | `const void *` | Data to load |
| `size` | `size_t` | Size of the data to load |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_fontloadfromfd}

### C2D_FontLoadFromFD

```cpp
C2D_Font C2D_FontLoadFromFD(int fd)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:35

Load a font from file descriptor.

#### Returns
Font handle

#### Referenced by

- [`Font::C2D_FontLoadFromFD`](#c2d_fontloadfromfd)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `fd` | `int` | File descriptor used to load data |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_fontloadfromhandle}

### C2D_FontLoadFromHandle

```cpp
C2D_Font C2D_FontLoadFromHandle(FILE * f)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:42

Load font from stdio file handle.

#### Returns
Font handle

#### Referenced by

- [`Font::C2D_FontLoadFromHandle`](#c2d_fontloadfromhandle)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `f` | `FILE *` | File handle used to load data |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_fontloadsystem}

### C2D_FontLoadSystem

```cpp
C2D_Font C2D_FontLoadSystem(CFG_Region region)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:50

Load corresponding font from system archive.

#### Returns
Font handle 

:::note
JPN, USA, EUR, and AUS all use the same font. 

:::

#### Referenced by

- [`Font::C2D_FontLoadSystem`](#c2d_fontloadsystem)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `region` | [`CFG_Region`](api.md#cfg_region) | Region to get font from |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_fontfree}

### C2D_FontFree

```cpp
void C2D_FontFree(C2D_Font font)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:55

Free a font.

#### Referenced by

- [`Font::C2D_FontFree`](#c2d_fontfree)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | `C2D_Font` | Font handle |

---

{#c2d_fontsetfilter}

### C2D_FontSetFilter

```cpp
void C2D_FontSetFilter(C2D_Font font, GPU_TEXTURE_FILTER_PARAM magFilter, GPU_TEXTURE_FILTER_PARAM minFilter)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:62

Set a font's texture filter.

#### Referenced by

- [`Font::C2D_FontSetFilter`](#c2d_fontsetfilter)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | `C2D_Font` | Font handle |
| `magFilter` | [`GPU_TEXTURE_FILTER_PARAM`](api.md#gpu_texture_filter_param) | the magnification filter |
| `minFilter` | [`GPU_TEXTURE_FILTER_PARAM`](api.md#gpu_texture_filter_param) | the minification filter |

---

{#c2d_fontglyphindexfromcodepoint}

### C2D_FontGlyphIndexFromCodePoint

```cpp
int C2D_FontGlyphIndexFromCodePoint(C2D_Font font, u32 codepoint)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:70

Find the glyph index of a codepoint, or returns the default.

#### Returns
Glyph index

#### Referenced by

- [`Font::C2D_FontGlyphIndexFromCodePoint`](#c2d_fontglyphindexfromcodepoint)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | `C2D_Font` | Font to search, or NULL for system font |
| `codepoint` | [`u32`](api.md#u32) | Codepoint to search for |

#### Return Values

| Value | Description |
|-------|-------------|
| `font->cfnt->finf.alterCharIndex` | The codepoint does not exist in the font |

---

{#c2d_fontgetcharwidthinfo}

### C2D_FontGetCharWidthInfo

```cpp
charWidthInfo_s * C2D_FontGetCharWidthInfo(C2D_Font font, int glyphIndex)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:77

Get character width info for a given index.

#### Returns
Width info for glyph

#### Referenced by

- [`Font::C2D_FontGetCharWidthInfo`](#c2d_fontgetcharwidthinfo)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | `C2D_Font` | Font to read from, or NULL for system font |
| `glyphIndex` | `int` | Index to get the width of |

---

{#c2d_fontcalcglyphpos}

### C2D_FontCalcGlyphPos

```cpp
void C2D_FontCalcGlyphPos(C2D_Font font, fontGlyphPos_s * out, int glyphIndex, u32 flags, float scaleX, float scaleY)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:87

Calculate glyph position of given index.

#### Referenced by

- [`Font::C2D_FontCalcGlyphPos`](#c2d_fontcalcglyphpos)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | `C2D_Font` | Font to read from, or NULL for system font |
| `out` | [`fontGlyphPos_s`](api.md#fontglyphpos_s) * | Glyph position |
| `glyphIndex` | `int` | Index to get position of |
| `flags` | [`u32`](api.md#u32) | Misc flags |
| `scaleX` | `float` | Size to scale in X |
| `scaleY` | `float` | Size to scale in Y |

---

{#c2d_fontgetinfo}

### C2D_FontGetInfo

```cpp
FINF_s * C2D_FontGetInfo(C2D_Font font)
```

Defined in C:/devkitPro/libctru/include/c2d/font.h:93

Get the font info structure associated with the font.

#### Returns
FINF associated with the font

#### Referenced by

- [`Font::C2D_FontGetInfo`](#c2d_fontgetinfo)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | `C2D_Font` | Font to read from, or NULL for the system font |

