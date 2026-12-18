{#consolefont}

# ConsoleFont

```cpp
#include <console.h>
```

```cpp
struct ConsoleFont
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:41

A font struct for the console.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) * | [`gfx`](#gfx)  | A pointer to the font graphics. |
| [`u16`](api.md#u16) | [`asciiOffset`](#asciioffset)  | Offset to the first valid character in the font table. |
| [`u16`](api.md#u16) | [`numChars`](#numchars)  | Number of characters in the font graphics. |

---

{#gfx}

### gfx

```cpp
u8 * gfx
```

Type: [`u8`](api.md#u8) *

Defined in C:/devkitPro/libctru/include/3ds/console.h:43

A pointer to the font graphics.

---

{#asciioffset}

### asciiOffset

```cpp
u16 asciiOffset
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/console.h:44

Offset to the first valid character in the font table.

---

{#numchars}

### numChars

```cpp
u16 numChars
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/console.h:45

Number of characters in the font graphics.

