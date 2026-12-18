{#printconsole}

# PrintConsole

```cpp
#include <console.h>
```

```cpp
struct PrintConsole
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:76

Console structure used to store the state of a console render context.

Default values from [consoleGetDefault()](api.md#consolegetdefault); 
```cpp
PrintConsole defaultConsole =
{
    //Font:
    {
        (u8*)default_font_bin, //font gfx
        0, //first ascii character in the set
        128, //number of characters in the font set
 },
 0,0, //cursorX cursorY
 0,0, //prevcursorX prevcursorY
 40, //console width
 30, //console height
 0,  //window x
 0,  //window y
 32, //window width
 24, //window height
 3, //tab size
 0, //font character offset
 0,  //print callback
 false //console initialized
};
```

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`ConsoleFont`](doxy-ConsoleFont.md#consolefont) | [`font`](#font-1)  | Font of the console. |
| [`u16`](api.md#u16) * | [`frameBuffer`](#framebuffer)  | Framebuffer address. |
| `int` | [`cursorX`](#cursorx)  | Current X location of the cursor (as a tile offset by default). |
| `int` | [`cursorY`](#cursory)  | Current Y location of the cursor (as a tile offset by default). |
| `int` | [`prevCursorX`](#prevcursorx)  | Internal state. |
| `int` | [`prevCursorY`](#prevcursory)  | Internal state. |
| `int` | [`consoleWidth`](#consolewidth)  | Width of the console hardware layer in characters. |
| `int` | [`consoleHeight`](#consoleheight)  | Height of the console hardware layer in characters. |
| `int` | [`windowX`](#windowx)  | Window X location in characters (not implemented). |
| `int` | [`windowY`](#windowy)  | Window Y location in characters (not implemented). |
| `int` | [`windowWidth`](#windowwidth)  | Window width in characters (not implemented). |
| `int` | [`windowHeight`](#windowheight)  | Window height in characters (not implemented). |
| `int` | [`tabSize`](#tabsize)  | Size of a tab. |
| [`u16`](api.md#u16) | [`fg`](#fg)  | Foreground color. |
| [`u16`](api.md#u16) | [`bg`](#bg)  | Background color. |
| `int` | [`flags`](#flags-2)  | Reverse/bright flags. |
| [`ConsolePrint`](api.md#consoleprint) | [`PrintChar`](#printchar)  | Callback for printing a character. Should return true if it has handled rendering the graphics (else the print engine will attempt to render via tiles). |
| `bool` | [`consoleInitialised`](#consoleinitialised)  | True if the console is initialized. |

---

{#font-1}

### font

```cpp
ConsoleFont font
```

Type: [`ConsoleFont`](doxy-ConsoleFont.md#consolefont)

Defined in C:/devkitPro/libctru/include/3ds/console.h:78

Font of the console.

---

{#framebuffer}

### frameBuffer

```cpp
u16 * frameBuffer
```

Type: [`u16`](api.md#u16) *

Defined in C:/devkitPro/libctru/include/3ds/console.h:80

Framebuffer address.

---

{#cursorx}

### cursorX

```cpp
int cursorX
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:82

Current X location of the cursor (as a tile offset by default).

---

{#cursory}

### cursorY

```cpp
int cursorY
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:83

Current Y location of the cursor (as a tile offset by default).

---

{#prevcursorx}

### prevCursorX

```cpp
int prevCursorX
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:85

Internal state.

---

{#prevcursory}

### prevCursorY

```cpp
int prevCursorY
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:86

Internal state.

---

{#consolewidth}

### consoleWidth

```cpp
int consoleWidth
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:88

Width of the console hardware layer in characters.

---

{#consoleheight}

### consoleHeight

```cpp
int consoleHeight
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:89

Height of the console hardware layer in characters.

---

{#windowx}

### windowX

```cpp
int windowX
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:91

Window X location in characters (not implemented).

---

{#windowy}

### windowY

```cpp
int windowY
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:92

Window Y location in characters (not implemented).

---

{#windowwidth}

### windowWidth

```cpp
int windowWidth
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:93

Window width in characters (not implemented).

---

{#windowheight}

### windowHeight

```cpp
int windowHeight
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:94

Window height in characters (not implemented).

---

{#tabsize}

### tabSize

```cpp
int tabSize
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:96

Size of a tab.

---

{#fg}

### fg

```cpp
u16 fg
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/console.h:97

Foreground color.

---

{#bg}

### bg

```cpp
u16 bg
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/console.h:98

Background color.

---

{#flags-2}

### flags

```cpp
int flags
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:99

Reverse/bright flags.

---

{#printchar}

### PrintChar

```cpp
ConsolePrint PrintChar
```

Type: [`ConsolePrint`](api.md#consoleprint)

Defined in C:/devkitPro/libctru/include/3ds/console.h:101

Callback for printing a character. Should return true if it has handled rendering the graphics (else the print engine will attempt to render via tiles).

---

{#consoleinitialised}

### consoleInitialised

```cpp
bool consoleInitialised
```

Defined in C:/devkitPro/libctru/include/3ds/console.h:103

True if the console is initialized.

