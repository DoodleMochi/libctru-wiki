{#textdrawingfunctions}

# Text drawing functions

## Classes

| Name | Description |
|------|-------------|
| [`C2D_Text`](#c2d_text) | Text object. |

## Enumerations

| Name | Description |
|------|-------------|
| [`@314105330102034346113302016373031213357227201322`](#314105330102034346113302016373031213357227201322)  |  |

---

{#314105330102034346113302016373031213357227201322}

### @314105330102034346113302016373031213357227201322

```cpp
enum @314105330102034346113302016373031213357227201322
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:28

| Value | Description |
|-------|-------------|
| `C2D_AtBaseline` | Matches the Y coordinate with the baseline of the font. |
| `C2D_WithColor` | Draws text with color. Requires a [u32](api.md#u32) color value. |
| `C2D_AlignLeft` | Draws text aligned to the left. This is the default. |
| `C2D_AlignRight` | Draws text aligned to the right. |
| `C2D_AlignCenter` | Draws text centered. |
| `C2D_AlignJustified` | Draws text justified. When C2D_WordWrap is not specified, right edge is x + scaleX*text->width. Otherwise, right edge is x + the width specified for those values. |
| `C2D_AlignMask` | Bitmask for alignment values. |
| `C2D_WordWrap` | Draws text with wrapping of full words before specified width. Requires a float value, passed after color if C2D_WithColor is specified. |
## Functions

| Return | Name | Description |
|--------|------|-------------|
| `C2D_TextBuf` | [`C2D_TextBufNew`](#c2d_textbufnew)  | Creates a new text buffer. |
| `C2D_TextBuf` | [`C2D_TextBufResize`](#c2d_textbufresize)  | Resizes a text buffer. |
| `void` | [`C2D_TextBufDelete`](#c2d_textbufdelete)  | Deletes a text buffer. |
| `void` | [`C2D_TextBufClear`](#c2d_textbufclear)  | Clears all stored text in a buffer. |
| `size_t` | [`C2D_TextBufGetNumGlyphs`](#c2d_textbufgetnumglyphs)  | Retrieves the number of glyphs stored in a text buffer. |
| `const char *` | [`C2D_TextParseLine`](#c2d_textparseline)  | Parses and adds a single line of text to a text buffer. |
| `const char *` | [`C2D_TextFontParseLine`](#c2d_textfontparseline)  | Parses and adds a single line of text to a text buffer. |
| `const char *` | [`C2D_TextParse`](#c2d_textparse)  | Parses and adds arbitrary text (including newlines) to a text buffer. |
| `const char *` | [`C2D_TextFontParse`](#c2d_textfontparse)  | Parses and adds arbitrary text (including newlines) to a text buffer. |
| `void` | [`C2D_TextOptimize`](#c2d_textoptimize)  | Optimizes a text object in order to be drawn more efficiently. |
| `void` | [`C2D_TextGetDimensions`](#c2d_textgetdimensions)  | Retrieves the total dimensions of a text object. |
| `void` | [`C2D_DrawText`](#c2d_drawtext)  | Draws text using the GPU. |

---

{#c2d_textbufnew}

### C2D_TextBufNew

```cpp
C2D_TextBuf C2D_TextBufNew(size_t maxGlyphs)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:44

Creates a new text buffer.

#### Returns
Text buffer handle (or NULL on failure).

#### Referenced by

- [`Text::C2D_TextBufNew`](#c2d_textbufnew)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `maxGlyphs` | `size_t` | Maximum number of glyphs that can be stored in the buffer. |

---

{#c2d_textbufresize}

### C2D_TextBufResize

```cpp
C2D_TextBuf C2D_TextBufResize(C2D_TextBuf buf, size_t maxGlyphs)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:52

Resizes a text buffer.

#### Returns
New text buffer handle (or NULL on failure). 

:::note
If successful, old text buffer handle becomes invalid. 

:::

#### Referenced by

- [`Text::C2D_TextBufResize`](#c2d_textbufresize)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `buf` | `C2D_TextBuf` | Text buffer to resize. |
| `maxGlyphs` | `size_t` | Maximum number of glyphs that can be stored in the buffer. |

---

{#c2d_textbufdelete}

### C2D_TextBufDelete

```cpp
void C2D_TextBufDelete(C2D_TextBuf buf)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:59

Deletes a text buffer.

:::note
This also invalidates all text objects previously created with this buffer. 

:::

#### Referenced by

- [`Text::C2D_TextBufDelete`](#c2d_textbufdelete)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `buf` | `C2D_TextBuf` | Text buffer handle. |

---

{#c2d_textbufclear}

### C2D_TextBufClear

```cpp
void C2D_TextBufClear(C2D_TextBuf buf)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:64

Clears all stored text in a buffer.

#### Referenced by

- [`Text::C2D_TextBufClear`](#c2d_textbufclear)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `buf` | `C2D_TextBuf` | Text buffer handle. |

---

{#c2d_textbufgetnumglyphs}

### C2D_TextBufGetNumGlyphs

```cpp
size_t C2D_TextBufGetNumGlyphs(C2D_TextBuf buf)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:70

Retrieves the number of glyphs stored in a text buffer.

#### Returns
The number of glyphs.

#### Referenced by

- [`Text::C2D_TextBufGetNumGlyphs`](#c2d_textbufgetnumglyphs)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `buf` | `C2D_TextBuf` | Text buffer handle. |

---

{#c2d_textparseline}

### C2D_TextParseLine

```cpp
const char * C2D_TextParseLine(C2D_Text * text, C2D_TextBuf buf, const char * str, u32 lineNo)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:84

Parses and adds a single line of text to a text buffer.

:::note
Whitespace doesn't add any glyphs to the text buffer and is thus "free". 

:::

#### Returns
On success, a pointer to the character on which string processing stopped, which can be a newline ('<br/>
'; indicating that's where the line ended), the null character ('\0'; indicating the end of the string was reached), or any other character (indicating the text buffer is full and no more glyphs can be added). On failure, NULL.

#### Referenced by

- [`Text::C2D_TextParseLine`](#c2d_textparseline)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | [`C2D_Text`](#c2d_text) * | Pointer to text object to store information in. |
| `buf` | `C2D_TextBuf` | Text buffer handle. |
| `str` | `const char *` | String to parse. |
| `lineNo` | [`u32`](api.md#u32) | Line number assigned to the text (used to calculate vertical position). |

---

{#c2d_textfontparseline}

### C2D_TextFontParseLine

```cpp
const char * C2D_TextFontParseLine(C2D_Text * text, C2D_Font font, C2D_TextBuf buf, const char * str, u32 lineNo)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:99

Parses and adds a single line of text to a text buffer.

:::note
Whitespace doesn't add any glyphs to the text buffer and is thus "free". 

:::

#### Returns
On success, a pointer to the character on which string processing stopped, which can be a newline ('<br/>
'; indicating that's where the line ended), the null character ('\0'; indicating the end of the string was reached), or any other character (indicating the text buffer is full and no more glyphs can be added). On failure, NULL.

#### Referenced by

- [`Text::C2D_TextFontParseLine`](#c2d_textfontparseline)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | [`C2D_Text`](#c2d_text) * | Pointer to text object to store information in. |
| `font` | `C2D_Font` | Font to get glyphs from, or null for system font |
| `buf` | `C2D_TextBuf` | Text buffer handle. |
| `str` | `const char *` | String to parse. |
| `lineNo` | [`u32`](api.md#u32) | Line number assigned to the text (used to calculate vertical position). |

---

{#c2d_textparse}

### C2D_TextParse

```cpp
const char * C2D_TextParse(C2D_Text * text, C2D_TextBuf buf, const char * str)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:111

Parses and adds arbitrary text (including newlines) to a text buffer.

:::note
Whitespace doesn't add any glyphs to the text buffer and is thus "free". 

:::

#### Returns
On success, a pointer to the character on which string processing stopped, which can be the null character ('\0'; indicating the end of the string was reached), or any other character (indicating the text buffer is full and no more glyphs can be added). On failure, NULL.

#### Referenced by

- [`Text::C2D_TextParse`](#c2d_textparse)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | [`C2D_Text`](#c2d_text) * | Pointer to text object to store information in. |
| `buf` | `C2D_TextBuf` | Text buffer handle. |
| `str` | `const char *` | String to parse. |

---

{#c2d_textfontparse}

### C2D_TextFontParse

```cpp
const char * C2D_TextFontParse(C2D_Text * text, C2D_Font font, C2D_TextBuf buf, const char * str)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:124

Parses and adds arbitrary text (including newlines) to a text buffer.

:::note
Whitespace doesn't add any glyphs to the text buffer and is thus "free". 

:::

#### Returns
On success, a pointer to the character on which string processing stopped, which can be the null character ('\0'; indicating the end of the string was reached), or any other character (indicating the text buffer is full and no more glyphs can be added). On failure, NULL.

#### Referenced by

- [`Text::C2D_TextFontParse`](#c2d_textfontparse)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | [`C2D_Text`](#c2d_text) * | Pointer to text object to store information in. |
| `font` | `C2D_Font` | Font to get glyphs from, or null for system font |
| `buf` | `C2D_TextBuf` | Text buffer handle. |
| `str` | `const char *` | String to parse. |

---

{#c2d_textoptimize}

### C2D_TextOptimize

```cpp
void C2D_TextOptimize(const C2D_Text * text)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:129

Optimizes a text object in order to be drawn more efficiently.

#### Referenced by

- [`Text::C2D_TextOptimize`](#c2d_textoptimize)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | const [`C2D_Text`](#c2d_text) * | Pointer to text object. |

---

{#c2d_textgetdimensions}

### C2D_TextGetDimensions

```cpp
void C2D_TextGetDimensions(const C2D_Text * text, float scaleX, float scaleY, float * outWidth, float * outHeight)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:138

Retrieves the total dimensions of a text object.

#### Referenced by

- [`Text::C2D_TextGetDimensions`](#c2d_textgetdimensions)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | const [`C2D_Text`](#c2d_text) * | Pointer to text object. |
| `scaleX` | `float` | Horizontal size of the font. 1.0f corresponds to the native size of the font. |
| `scaleY` | `float` | Vertical size of the font. 1.0f corresponds to the native size of the font. |
| `outWidth` | `float *` | (optional) Variable in which to store the width of the text. |
| `outHeight` | `float *` | (optional) Variable in which to store the height of the text. |

---

{#c2d_drawtext}

### C2D_DrawText

```cpp
void C2D_DrawText(const C2D_Text * text, u32 flags, float x, float y, float z, float scaleX, float scaleY, ...)
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:152

Draws text using the GPU.

:::note
The default 3DS system font has a glyph height of 30px, and the baseline is at 25px. 

:::

#### Referenced by

- [`Text::C2D_DrawText`](#c2d_drawtext)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | const [`C2D_Text`](#c2d_text) * | Pointer to text object. |
| `flags` | [`u32`](api.md#u32) | Text drawing flags. |
| `x` | `float` | Horizontal position to draw the text on. |
| `y` | `float` | Vertical position to draw the text on. If C2D_AtBaseline is not specified (default), this is the top left corner of the block of text; otherwise this is the position of the baseline of the first line of text. |
| `z` | `float` | Depth value of the text. If unsure, pass 0.0f. |
| `scaleX` | `float` | Horizontal size of the font. 1.0f corresponds to the native size of the font. |
| `scaleY` | `float` | Vertical size of the font. 1.0f corresponds to the native size of the font. |


## Class Definitions

{#c2d_text}

### C2D_Text

```cpp
#include <text.h>
```

```cpp
struct C2D_Text
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:17

Text object.

#### Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `C2D_TextBuf` | [`buf`](#buf)  | Buffer associated with the text. |
| `size_t` | [`begin`](#begin)  | Reserved for internal use. |
| `size_t` | [`end`](#end)  | Reserved for internal use. |
| `float` | [`width`](#width)  | Width of the text in pixels, according to 1x scale metrics. |
| [`u32`](api.md#u32) | [`lines`](#lines)  | Number of lines in the text. |
| [`u32`](api.md#u32) | [`words`](#words)  | Number of words in the text. |
| `C2D_Font` | [`font`](#font)  | Font used to draw the text, or NULL for system font. |

---

{#buf}

##### buf

```cpp
C2D_TextBuf buf
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:19

Buffer associated with the text.

---

{#begin}

##### begin

```cpp
size_t begin
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:20

Reserved for internal use.

---

{#end}

##### end

```cpp
size_t end
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:21

Reserved for internal use.

---

{#width}

##### width

```cpp
float width
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:22

Width of the text in pixels, according to 1x scale metrics.

---

{#lines}

##### lines

```cpp
u32 lines
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/c2d/text.h:23

Number of lines in the text.

---

{#words}

##### words

```cpp
u32 words
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/c2d/text.h:24

Number of words in the text.

---

{#font}

##### font

```cpp
C2D_Font font
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:25

Font used to draw the text, or NULL for system font.

