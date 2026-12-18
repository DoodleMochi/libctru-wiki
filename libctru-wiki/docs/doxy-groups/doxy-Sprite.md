{#spritefunctions}

# Sprite functions

## Functions

| Return | Name | Description |
|--------|------|-------------|
| `void` | [`C2D_SpriteFromImage`](#c2d_spritefromimage) `static` `inline` | Initializes a sprite from an image. |
| `void` | [`C2D_SpriteFromSheet`](#c2d_spritefromsheet) `static` `inline` | Initializes a sprite from an image stored in a sprite sheet. |
| `void` | [`C2D_SpriteScale`](#c2d_spritescale) `static` `inline` | Scale sprite (relative). |
| `void` | [`C2D_SpriteRotate`](#c2d_spriterotate) `static` `inline` | Rotate sprite (relative). |
| `void` | [`C2D_SpriteRotateDegrees`](#c2d_spriterotatedegrees) `static` `inline` | Rotate sprite (relative). |
| `void` | [`C2D_SpriteMove`](#c2d_spritemove) `static` `inline` | Move sprite (relative). |
| `void` | [`C2D_SpriteSetScale`](#c2d_spritesetscale) `static` `inline` | Scale sprite (absolute). |
| `void` | [`C2D_SpriteSetRotation`](#c2d_spritesetrotation) `static` `inline` | Rotate sprite (absolute). |
| `void` | [`C2D_SpriteSetRotationDegrees`](#c2d_spritesetrotationdegrees) `static` `inline` | Rotate sprite (absolute). |
| `void` | [`C2D_SpriteSetCenter`](#c2d_spritesetcenter) `static` `inline` | Set the center of a sprite in values independent of the sprite size (absolute). |
| `void` | [`C2D_SpriteSetCenterRaw`](#c2d_spritesetcenterraw) `static` `inline` | Set the center of a sprite in terms of pixels (absolute). |
| `void` | [`C2D_SpriteSetPos`](#c2d_spritesetpos) `static` `inline` | Move sprite (absolute). |
| `void` | [`C2D_SpriteSetDepth`](#c2d_spritesetdepth) `static` `inline` | Sets the depth level of a sprite (absolute). |
| `bool` | [`C2D_DrawSprite`](#c2d_drawsprite) `static` `inline` | Draw sprite. |
| `bool` | [`C2D_DrawSpriteTinted`](#c2d_drawspritetinted) `static` `inline` | Draw sprite with color tinting. |

---

{#c2d_spritefromimage}

### C2D_SpriteFromImage

`static` `inline`

```cpp
static inline void C2D_SpriteFromImage(C2D_Sprite * sprite, C2D_Image image)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:22

Initializes a sprite from an image.

#### Referenced by

- [`Sprite::C2D_SpriteFromSheet`](#c2d_spritefromsheet)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `image` | [`C2D_Image`](api.md#c2d_image) | Image to use |

---

{#c2d_spritefromsheet}

### C2D_SpriteFromSheet

`static` `inline`

```cpp
static inline void C2D_SpriteFromSheet(C2D_Sprite * sprite, C2D_SpriteSheet sheet, size_t index)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:40

Initializes a sprite from an image stored in a sprite sheet.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sheet` | `C2D_SpriteSheet` | Sprite sheet handle |
| `index` | `size_t` | Index of the image inside the sprite sheet |

---

{#c2d_spritescale}

### C2D_SpriteScale

`static` `inline`

```cpp
static inline void C2D_SpriteScale(C2D_Sprite * sprite, float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:50

Scale sprite (relative).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `x` | `float` | X scale (negative values flip the sprite horizontally) |
| `y` | `float` | Y scale (negative values flip the sprite vertically) |

---

{#c2d_spriterotate}

### C2D_SpriteRotate

`static` `inline`

```cpp
static inline void C2D_SpriteRotate(C2D_Sprite * sprite, float radians)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:62

Rotate sprite (relative).

#### Referenced by

- [`Sprite::C2D_SpriteRotateDegrees`](#c2d_spriterotatedegrees)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `radians` | `float` | Amount to rotate in radians |

---

{#c2d_spriterotatedegrees}

### C2D_SpriteRotateDegrees

`static` `inline`

```cpp
static inline void C2D_SpriteRotateDegrees(C2D_Sprite * sprite, float degrees)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:71

Rotate sprite (relative).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `degrees` | `float` | Amount to rotate in degrees |

---

{#c2d_spritemove}

### C2D_SpriteMove

`static` `inline`

```cpp
static inline void C2D_SpriteMove(C2D_Sprite * sprite, float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:81

Move sprite (relative).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `x` | `float` | X translation |
| `y` | `float` | Y translation |

---

{#c2d_spritesetscale}

### C2D_SpriteSetScale

`static` `inline`

```cpp
static inline void C2D_SpriteSetScale(C2D_Sprite * sprite, float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:92

Scale sprite (absolute).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `x` | `float` | X scale (negative values flip the sprite horizontally) |
| `y` | `float` | Y scale (negative values flip the sprite vertically) |

---

{#c2d_spritesetrotation}

### C2D_SpriteSetRotation

`static` `inline`

```cpp
static inline void C2D_SpriteSetRotation(C2D_Sprite * sprite, float radians)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:106

Rotate sprite (absolute).

#### Referenced by

- [`Sprite::C2D_SpriteSetRotationDegrees`](#c2d_spritesetrotationdegrees)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `radians` | `float` | Amount to rotate in radians |

---

{#c2d_spritesetrotationdegrees}

### C2D_SpriteSetRotationDegrees

`static` `inline`

```cpp
static inline void C2D_SpriteSetRotationDegrees(C2D_Sprite * sprite, float degrees)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:115

Rotate sprite (absolute).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `degrees` | `float` | Amount to rotate in degrees |

---

{#c2d_spritesetcenter}

### C2D_SpriteSetCenter

`static` `inline`

```cpp
static inline void C2D_SpriteSetCenter(C2D_Sprite * sprite, float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:125

Set the center of a sprite in values independent of the sprite size (absolute).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `x` | `float` | X position of the center (0.0 through 1.0) |
| `y` | `float` | Y position of the center (0.0 through 1.0) |

---

{#c2d_spritesetcenterraw}

### C2D_SpriteSetCenterRaw

`static` `inline`

```cpp
static inline void C2D_SpriteSetCenterRaw(C2D_Sprite * sprite, float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:136

Set the center of a sprite in terms of pixels (absolute).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `x` | `float` | X position of the center (in pixels) |
| `y` | `float` | Y position of the center (in pixels) |

---

{#c2d_spritesetpos}

### C2D_SpriteSetPos

`static` `inline`

```cpp
static inline void C2D_SpriteSetPos(C2D_Sprite * sprite, float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:147

Move sprite (absolute).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `x` | `float` | X position |
| `y` | `float` | Y position |

---

{#c2d_spritesetdepth}

### C2D_SpriteSetDepth

`static` `inline`

```cpp
static inline void C2D_SpriteSetDepth(C2D_Sprite * sprite, float depth)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:157

Sets the depth level of a sprite (absolute).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | [`C2D_Sprite`](api.md#c2d_sprite) * | Pointer to sprite |
| `depth` | `float` | Depth value |

---

{#c2d_drawsprite}

### C2D_DrawSprite

`static` `inline`

```cpp
static inline bool C2D_DrawSprite(const C2D_Sprite * sprite)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:165

Draw sprite.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | const [`C2D_Sprite`](api.md#c2d_sprite) * | Sprite to draw |

---

{#c2d_drawspritetinted}

### C2D_DrawSpriteTinted

`static` `inline`

```cpp
static inline bool C2D_DrawSpriteTinted(const C2D_Sprite * sprite, const C2D_ImageTint * tint)
```

Defined in C:/devkitPro/libctru/include/c2d/sprite.h:174

Draw sprite with color tinting.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sprite` | const [`C2D_Sprite`](api.md#c2d_sprite) * | Sprite to draw |
| `tint` | const [`C2D_ImageTint`](api.md#c2d_imagetint) * | Color tinting parameters to apply to the sprite |

