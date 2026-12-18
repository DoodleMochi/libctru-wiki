{#spritesheetfunctions}

# Sprite sheet functions

## Functions

| Return | Name | Description |
|--------|------|-------------|
| `C2D_SpriteSheet` | [`C2D_SpriteSheetLoad`](#c2d_spritesheetload)  | Load a sprite sheet from file. |
| `C2D_SpriteSheet` | [`C2D_SpriteSheetLoadFromMem`](#c2d_spritesheetloadfrommem)  | Load a sprite sheet from memory. |
| `C2D_SpriteSheet` | [`C2D_SpriteSheetFromFD`](#c2d_spritesheetfromfd)  | Load sprite sheet from file descriptor. |
| `C2D_SpriteSheet` | [`C2D_SpriteSheetLoadFromHandle`](#c2d_spritesheetloadfromhandle)  | Load sprite sheet from stdio file handle. |
| `void` | [`C2D_SpriteSheetFree`](#c2d_spritesheetfree)  | Free a sprite sheet. |
| `size_t` | [`C2D_SpriteSheetCount`](#c2d_spritesheetcount)  | Retrieves the number of sprites in the specified sprite sheet. |
| [`C2D_Image`](api.md#c2d_image) | [`C2D_SpriteSheetGetImage`](#c2d_spritesheetgetimage)  | Retrieves the specified image from the specified sprite sheet. |

---

{#c2d_spritesheetload}

### C2D_SpriteSheetLoad

```cpp
C2D_SpriteSheet C2D_SpriteSheetLoad(const char * filename)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:20

Load a sprite sheet from file.

#### Returns
Sprite sheet handle

#### Referenced by

- [`SpriteSheet::C2D_SpriteSheetLoad`](#c2d_spritesheetload)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `filename` | `const char *` | Name of the sprite sheet file (.t3x) |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_spritesheetloadfrommem}

### C2D_SpriteSheetLoadFromMem

```cpp
C2D_SpriteSheet C2D_SpriteSheetLoadFromMem(const void * data, size_t size)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:28

Load a sprite sheet from memory.

#### Returns
Sprite sheet handle

#### Referenced by

- [`SpriteSheet::C2D_SpriteSheetLoadFromMem`](#c2d_spritesheetloadfrommem)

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

{#c2d_spritesheetfromfd}

### C2D_SpriteSheetFromFD

```cpp
C2D_SpriteSheet C2D_SpriteSheetFromFD(int fd)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:35

Load sprite sheet from file descriptor.

#### Returns
Sprite sheet handle

#### Referenced by

- [`SpriteSheet::C2D_SpriteSheetFromFD`](#c2d_spritesheetfromfd)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `fd` | `int` | File descriptor used to load data |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_spritesheetloadfromhandle}

### C2D_SpriteSheetLoadFromHandle

```cpp
C2D_SpriteSheet C2D_SpriteSheetLoadFromHandle(FILE * f)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:42

Load sprite sheet from stdio file handle.

#### Returns
Sprite sheet handle

#### Referenced by

- [`SpriteSheet::C2D_SpriteSheetLoadFromHandle`](#c2d_spritesheetloadfromhandle)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `f` | `FILE *` | File handle used to load data |

#### Return Values

| Value | Description |
|-------|-------------|
| `NULL` | Error |

---

{#c2d_spritesheetfree}

### C2D_SpriteSheetFree

```cpp
void C2D_SpriteSheetFree(C2D_SpriteSheet sheet)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:47

Free a sprite sheet.

#### Referenced by

- [`SpriteSheet::C2D_SpriteSheetFree`](#c2d_spritesheetfree)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sheet` | `C2D_SpriteSheet` | Sprite sheet handle |

---

{#c2d_spritesheetcount}

### C2D_SpriteSheetCount

```cpp
size_t C2D_SpriteSheetCount(C2D_SpriteSheet sheet)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:53

Retrieves the number of sprites in the specified sprite sheet.

#### Returns
Number of sprites

#### Referenced by

- [`SpriteSheet::C2D_SpriteSheetCount`](#c2d_spritesheetcount)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sheet` | `C2D_SpriteSheet` | Sprite sheet handle |

---

{#c2d_spritesheetgetimage}

### C2D_SpriteSheetGetImage

```cpp
C2D_Image C2D_SpriteSheetGetImage(C2D_SpriteSheet sheet, size_t index)
```

Defined in C:/devkitPro/libctru/include/c2d/spritesheet.h:60

Retrieves the specified image from the specified sprite sheet.

#### Returns
Image object

#### Referenced by

- [`Sprite::C2D_SpriteFromSheet`](doxy-Sprite.md#c2d_spritefromsheet)
- [`SpriteSheet::C2D_SpriteSheetGetImage`](#c2d_spritesheetgetimage)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sheet` | `C2D_SpriteSheet` | Sprite sheet handle |
| `index` | `size_t` | Index of the image to retrieve |

