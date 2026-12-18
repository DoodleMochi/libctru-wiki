{#helperfunctions}

# Helper functions

## Functions

| Return | Name | Description |
|--------|------|-------------|
| `C2D_CONSTEXPR float` | [`C2D_Clamp`](#c2d_clamp)  | Clamps a value between bounds. |
| C2D_CONSTEXPR [`u8`](api.md#u8) | [`C2D_FloatToU8`](#c2d_floattou8)  | Converts a float to [u8](api.md#u8). |
| C2D_CONSTEXPR [`u32`](api.md#u32) | [`C2D_Color32`](#c2d_color32)  | Builds a 32-bit RGBA color value. |
| C2D_CONSTEXPR [`u32`](api.md#u32) | [`C2D_Color32f`](#c2d_color32f)  | Builds a 32-bit RGBA color value from float values. |
| `void` | [`C2D_SetImageTint`](#c2d_setimagetint) `static` `inline` | Configures one corner of an image tint structure. |
| `void` | [`C2D_PlainImageTint`](#c2d_plainimagetint) `static` `inline` | Configures an image tint structure with the specified tint parameters applied to all corners. |
| `void` | [`C2D_AlphaImageTint`](#c2d_alphaimagetint) `static` `inline` | Configures an image tint structure to just apply transparency to the image. |
| `void` | [`C2D_TopImageTint`](#c2d_topimagetint) `static` `inline` | Configures an image tint structure with the specified tint parameters applied to the top side (e.g. for gradients). |
| `void` | [`C2D_BottomImageTint`](#c2d_bottomimagetint) `static` `inline` | Configures an image tint structure with the specified tint parameters applied to the bottom side (e.g. for gradients). |
| `void` | [`C2D_LeftImageTint`](#c2d_leftimagetint) `static` `inline` | Configures an image tint structure with the specified tint parameters applied to the left side (e.g. for gradients). |
| `void` | [`C2D_RightImageTint`](#c2d_rightimagetint) `static` `inline` | Configures an image tint structure with the specified tint parameters applied to the right side (e.g. for gradients). |

---

{#c2d_clamp}

### C2D_Clamp

```cpp
C2D_CONSTEXPR float C2D_Clamp(float x, float min, float max)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:81

Clamps a value between bounds.

#### Returns
The clamped value

#### Referenced by

- [`Helper::C2D_Clamp`](#c2d_clamp)
- [`Helper::C2D_FloatToU8`](#c2d_floattou8)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | The value to clamp |
| `min` | `float` | The lower bound |
| `max` | `float` | The upper bound |

---

{#c2d_floattou8}

### C2D_FloatToU8

```cpp
C2D_CONSTEXPR u8 C2D_FloatToU8(float x)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:90

Converts a float to [u8](api.md#u8).

#### Returns
Output value (0~255)

#### Referenced by

- [`Helper::C2D_Color32f`](#c2d_color32f)
- [`Helper::C2D_FloatToU8`](#c2d_floattou8)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | Input value (0.0~1.0) |

---

{#c2d_color32}

### C2D_Color32

```cpp
C2D_CONSTEXPR u32 C2D_Color32(u8 r, u8 g, u8 b, u8 a)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:102

Builds a 32-bit RGBA color value.

#### Returns
The 32-bit RGBA color value

#### Referenced by

- [`Helper::C2D_Color32`](#c2d_color32)
- [`Helper::C2D_Color32f`](#c2d_color32f)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `r` | [`u8`](api.md#u8) | Red component (0~255) |
| `g` | [`u8`](api.md#u8) | Green component (0~255) |
| `b` | [`u8`](api.md#u8) | Blue component (0~255) |
| `a` | [`u8`](api.md#u8) | Alpha component (0~255) |

---

{#c2d_color32f}

### C2D_Color32f

```cpp
C2D_CONSTEXPR u32 C2D_Color32f(float r, float g, float b, float a)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:114

Builds a 32-bit RGBA color value from float values.

#### Returns
The 32-bit RGBA color value

#### Referenced by

- [`Helper::C2D_AlphaImageTint`](#c2d_alphaimagetint)
- [`Helper::C2D_Color32f`](#c2d_color32f)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `r` | `float` | Red component (0.0~1.0) |
| `g` | `float` | Green component (0.0~1.0) |
| `b` | `float` | Blue component (0.0~1.0) |
| `a` | `float` | Alpha component (0.0~1.0) |

---

{#c2d_setimagetint}

### C2D_SetImageTint

`static` `inline`

```cpp
static inline void C2D_SetImageTint(C2D_ImageTint * tint, C2D_Corner corner, u32 color, float blend)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:125

Configures one corner of an image tint structure.

#### Referenced by

- [`Helper::C2D_BottomImageTint`](#c2d_bottomimagetint)
- [`Helper::C2D_LeftImageTint`](#c2d_leftimagetint)
- [`Helper::C2D_PlainImageTint`](#c2d_plainimagetint)
- [`Helper::C2D_RightImageTint`](#c2d_rightimagetint)
- [`Helper::C2D_SetImageTint`](#c2d_setimagetint)
- [`Helper::C2D_TopImageTint`](#c2d_topimagetint)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `corner` | [`C2D_Corner`](api.md#c2d_corner) | The corner of the image to tint |
| `color` | [`u32`](api.md#u32) | RGB tint color and Alpha transparency |
| `blend` | `float` | Blending strength of the tint color (0.0~1.0) |

---

{#c2d_plainimagetint}

### C2D_PlainImageTint

`static` `inline`

```cpp
static inline void C2D_PlainImageTint(C2D_ImageTint * tint, u32 color, float blend)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:136

Configures an image tint structure with the specified tint parameters applied to all corners.

#### Referenced by

- [`Helper::C2D_AlphaImageTint`](#c2d_alphaimagetint)
- [`Helper::C2D_PlainImageTint`](#c2d_plainimagetint)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `color` | [`u32`](api.md#u32) | RGB tint color and Alpha transparency |
| `blend` | `float` | Blending strength of the tint color (0.0~1.0) |

---

{#c2d_alphaimagetint}

### C2D_AlphaImageTint

`static` `inline`

```cpp
static inline void C2D_AlphaImageTint(C2D_ImageTint * tint, float alpha)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:148

Configures an image tint structure to just apply transparency to the image.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `alpha` | `float` | Alpha transparency value to apply to the image |

---

{#c2d_topimagetint}

### C2D_TopImageTint

`static` `inline`

```cpp
static inline void C2D_TopImageTint(C2D_ImageTint * tint, u32 color, float blend)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:158

Configures an image tint structure with the specified tint parameters applied to the top side (e.g. for gradients).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `color` | [`u32`](api.md#u32) | RGB tint color and Alpha transparency |
| `blend` | `float` | Blending strength of the tint color (0.0~1.0) |

---

{#c2d_bottomimagetint}

### C2D_BottomImageTint

`static` `inline`

```cpp
static inline void C2D_BottomImageTint(C2D_ImageTint * tint, u32 color, float blend)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:169

Configures an image tint structure with the specified tint parameters applied to the bottom side (e.g. for gradients).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `color` | [`u32`](api.md#u32) | RGB tint color and Alpha transparency |
| `blend` | `float` | Blending strength of the tint color (0.0~1.0) |

---

{#c2d_leftimagetint}

### C2D_LeftImageTint

`static` `inline`

```cpp
static inline void C2D_LeftImageTint(C2D_ImageTint * tint, u32 color, float blend)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:180

Configures an image tint structure with the specified tint parameters applied to the left side (e.g. for gradients).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `color` | [`u32`](api.md#u32) | RGB tint color and Alpha transparency |
| `blend` | `float` | Blending strength of the tint color (0.0~1.0) |

---

{#c2d_rightimagetint}

### C2D_RightImageTint

`static` `inline`

```cpp
static inline void C2D_RightImageTint(C2D_ImageTint * tint, u32 color, float blend)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:191

Configures an image tint structure with the specified tint parameters applied to the right side (e.g. for gradients).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tint` | [`C2D_ImageTint`](api.md#c2d_imagetint) * | Image tint structure |
| `color` | [`u32`](api.md#u32) | RGB tint color and Alpha transparency |
| `blend` | `float` | Blending strength of the tint color (0.0~1.0) |

