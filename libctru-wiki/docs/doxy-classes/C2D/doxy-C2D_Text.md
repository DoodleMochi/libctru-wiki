{#c2d_text}

# C2D_Text

```cpp
#include <text.h>
```

```cpp
struct C2D_Text
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:17

Text object.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `C2D_TextBuf` | [`buf`](#buf)  | Buffer associated with the text. |
| `size_t` | [`begin`](#begin)  | Reserved for internal use. |
| `size_t` | [`end`](#end)  | Reserved for internal use. |
| `float` | [`width`](#width)  | Width of the text in pixels, according to 1x scale metrics. |
| [`u32`](../api.md#u32) | [`lines`](#lines)  | Number of lines in the text. |
| [`u32`](../api.md#u32) | [`words`](#words)  | Number of words in the text. |
| `C2D_Font` | [`font`](#font)  | Font used to draw the text, or NULL for system font. |

---

{#buf}

### buf

```cpp
C2D_TextBuf buf
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:19

Buffer associated with the text.

---

{#begin}

### begin

```cpp
size_t begin
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:20

Reserved for internal use.

---

{#end}

### end

```cpp
size_t end
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:21

Reserved for internal use.

---

{#width}

### width

```cpp
float width
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:22

Width of the text in pixels, according to 1x scale metrics.

---

{#lines}

### lines

```cpp
u32 lines
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/c2d/text.h:23

Number of lines in the text.

---

{#words}

### words

```cpp
u32 words
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/c2d/text.h:24

Number of words in the text.

---

{#font}

### font

```cpp
C2D_Font font
```

Defined in C:/devkitPro/libctru/include/c2d/text.h:25

Font used to draw the text, or NULL for system font.

