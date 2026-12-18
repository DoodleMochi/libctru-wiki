{#drawingfunctions}

# Drawing functions

## Functions

| Return | Name | Description |
|--------|------|-------------|
| `bool` | [`C2D_DrawImage`](#c2d_drawimage)  | Draws an image using the GPU (variant accepting [C2D_DrawParams](api.md#c2d_drawparams)). |
| `bool` | [`C2D_DrawImageAt`](#c2d_drawimageat) `static` `inline` | Draws an image using the GPU (variant accepting position/scaling). |
| `bool` | [`C2D_DrawImageAtRotated`](#c2d_drawimageatrotated) `static` `inline` | Draws an image using the GPU (variant accepting position/scaling/rotation). |
| `bool` | [`C2D_DrawTriangle`](#c2d_drawtriangle)  | Draws a plain triangle using the GPU. |
| `bool` | [`C2D_DrawLine`](#c2d_drawline)  | Draws a plain line using the GPU. |
| `bool` | [`C2D_DrawRectangle`](#c2d_drawrectangle)  | Draws a plain rectangle using the GPU. |
| `bool` | [`C2D_DrawRectSolid`](#c2d_drawrectsolid) `static` `inline` | Draws a plain rectangle using the GPU (with a solid color). |
| `bool` | [`C2D_DrawEllipse`](#c2d_drawellipse)  | Draws an ellipse using the GPU. |
| `bool` | [`C2D_DrawEllipseSolid`](#c2d_drawellipsesolid) `static` `inline` | Draws a ellipse using the GPU (with a solid color). |
| `bool` | [`C2D_DrawCircle`](#c2d_drawcircle) `static` `inline` | Draws a circle (an ellipse with identical width and height) using the GPU. |
| `bool` | [`C2D_DrawCircleSolid`](#c2d_drawcirclesolid) `static` `inline` | Draws a circle (an ellipse with identical width and height) using the GPU (with a solid color). |

---

{#c2d_drawimage}

### C2D_DrawImage

```cpp
bool C2D_DrawImage(C2D_Image img, const C2D_DrawParams * params, const C2D_ImageTint *tint C2D_OPTIONAL)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:339

Draws an image using the GPU (variant accepting [C2D_DrawParams](api.md#c2d_drawparams)).

#### Returns
true on success, false on failure

#### Referenced by

- [`Drawing::C2D_DrawImage`](#c2d_drawimage)
- [`Drawing::C2D_DrawImageAt`](#c2d_drawimageat)
- [`Drawing::C2D_DrawImageAtRotated`](#c2d_drawimageatrotated)
- [`Sprite::C2D_DrawSprite`](doxy-Sprite.md#c2d_drawsprite)
- [`Sprite::C2D_DrawSpriteTinted`](doxy-Sprite.md#c2d_drawspritetinted)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `img` | [`C2D_Image`](api.md#c2d_image) | [Handle](api.md#handle) of the image to draw |
| `params` | const [`C2D_DrawParams`](api.md#c2d_drawparams) * | Parameters with which to draw the image |

---

{#c2d_drawimageat}

### C2D_DrawImageAt

`static` `inline`

```cpp
static inline bool C2D_DrawImageAt(C2D_Image img, float x, float y, float depth, const C2D_ImageTint *tint C2D_OPTIONAL, float scaleX C2D_OPTIONAL, float scaleY C2D_OPTIONAL)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:350

Draws an image using the GPU (variant accepting position/scaling).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `img` | [`C2D_Image`](api.md#c2d_image) | [Handle](api.md#handle) of the image to draw |
| `x` | `float` | X coordinate at which to place the top left corner of the image |
| `y` | `float` | Y coordinate at which to place the top left corner of the image |
| `depth` | `float` | Depth value to draw the image with |

---

{#c2d_drawimageatrotated}

### C2D_DrawImageAtRotated

`static` `inline`

```cpp
static inline bool C2D_DrawImageAtRotated(C2D_Image img, float x, float y, float depth, float angle, const C2D_ImageTint *tint C2D_OPTIONAL, float scaleX C2D_OPTIONAL, float scaleY C2D_OPTIONAL)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:373

Draws an image using the GPU (variant accepting position/scaling/rotation).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `img` | [`C2D_Image`](api.md#c2d_image) | [Handle](api.md#handle) of the image to draw |
| `x` | `float` | X coordinate at which to place the center of the image |
| `y` | `float` | Y coordinate at which to place the center of the image |
| `depth` | `float` | Depth value to draw the image with |
| `angle` | `float` | Angle (in radians) to rotate the image by, counter-clockwise |

---

{#c2d_drawtriangle}

### C2D_DrawTriangle

```cpp
bool C2D_DrawTriangle(float x0, float y0, u32 clr0, float x1, float y1, u32 clr1, float x2, float y2, u32 clr2, float depth)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:398

Draws a plain triangle using the GPU.

#### Referenced by

- [`Drawing::C2D_DrawTriangle`](#c2d_drawtriangle)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x0` | `float` | X coordinate of the first vertex of the triangle |
| `y0` | `float` | Y coordinate of the first vertex of the triangle |
| `clr0` | [`u32`](api.md#u32) | 32-bit RGBA color of the first vertex of the triangle |
| `x1` | `float` | X coordinate of the second vertex of the triangle |
| `y1` | `float` | Y coordinate of the second vertex of the triangle |
| `clr1` | [`u32`](api.md#u32) | 32-bit RGBA color of the second vertex of the triangle |
| `x2` | `float` | X coordinate of the third vertex of the triangle |
| `y2` | `float` | Y coordinate of the third vertex of the triangle |
| `clr2` | [`u32`](api.md#u32) | 32-bit RGBA color of the third vertex of the triangle |
| `depth` | `float` | Depth value to draw the triangle with |

---

{#c2d_drawline}

### C2D_DrawLine

```cpp
bool C2D_DrawLine(float x0, float y0, u32 clr0, float x1, float y1, u32 clr1, float thickness, float depth)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:414

Draws a plain line using the GPU.

#### Referenced by

- [`Drawing::C2D_DrawLine`](#c2d_drawline)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x0` | `float` | X coordinate of the first vertex of the line |
| `y0` | `float` | Y coordinate of the first vertex of the line |
| `clr0` | [`u32`](api.md#u32) | 32-bit RGBA color of the first vertex of the line |
| `x1` | `float` | X coordinate of the second vertex of the line |
| `y1` | `float` | Y coordinate of the second vertex of the line |
| `clr1` | [`u32`](api.md#u32) | 32-bit RGBA color of the second vertex of the line |
| `thickness` | `float` | Thickness, in pixels, of the line |
| `depth` | `float` | Depth value to draw the line with |

---

{#c2d_drawrectangle}

### C2D_DrawRectangle

```cpp
bool C2D_DrawRectangle(float x, float y, float z, float w, float h, u32 clr0, u32 clr1, u32 clr2, u32 clr3)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:430

Draws a plain rectangle using the GPU.

#### Referenced by

- [`Drawing::C2D_DrawRectangle`](#c2d_drawrectangle)
- [`Drawing::C2D_DrawRectSolid`](#c2d_drawrectsolid)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | X coordinate of the top-left vertex of the rectangle |
| `y` | `float` | Y coordinate of the top-left vertex of the rectangle |
| `z` | `float` | Z coordinate (depth value) to draw the rectangle with |
| `w` | `float` | Width of the rectangle |
| `h` | `float` | Height of the rectangle |
| `clr0` | [`u32`](api.md#u32) | 32-bit RGBA color of the top-left corner of the rectangle |
| `clr1` | [`u32`](api.md#u32) | 32-bit RGBA color of the top-right corner of the rectangle |
| `clr2` | [`u32`](api.md#u32) | 32-bit RGBA color of the bottom-left corner of the rectangle |
| `clr3` | [`u32`](api.md#u32) | 32-bit RGBA color of the bottom-right corner of the rectangle |

---

{#c2d_drawrectsolid}

### C2D_DrawRectSolid

`static` `inline`

```cpp
static inline bool C2D_DrawRectSolid(float x, float y, float z, float w, float h, u32 clr)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:442

Draws a plain rectangle using the GPU (with a solid color).

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | X coordinate of the top-left vertex of the rectangle |
| `y` | `float` | Y coordinate of the top-left vertex of the rectangle |
| `z` | `float` | Z coordinate (depth value) to draw the rectangle with |
| `w` | `float` | Width of the rectangle |
| `h` | `float` | Height of the rectangle |
| `clr` | [`u32`](api.md#u32) | 32-bit RGBA color of the rectangle |

---

{#c2d_drawellipse}

### C2D_DrawEllipse

```cpp
bool C2D_DrawEllipse(float x, float y, float z, float w, float h, u32 clr0, u32 clr1, u32 clr2, u32 clr3)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:461

Draws an ellipse using the GPU.

:::note
Switching to and from "circle mode" internally requires an expensive state change. As such, the recommended usage of this feature is to draw all non-circular objects first, then draw all circular objects. 

:::

#### Referenced by

- [`Drawing::C2D_DrawCircle`](#c2d_drawcircle)
- [`Drawing::C2D_DrawEllipse`](#c2d_drawellipse)
- [`Drawing::C2D_DrawEllipseSolid`](#c2d_drawellipsesolid)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | X coordinate of the top-left vertex of the ellipse |
| `y` | `float` | Y coordinate of the top-left vertex of the ellipse |
| `z` | `float` | Z coordinate (depth value) to draw the ellipse with |
| `w` | `float` | Width of the ellipse |
| `h` | `float` | Height of the ellipse |
| `clr0` | [`u32`](api.md#u32) | 32-bit RGBA color of the top-left corner of the ellipse |
| `clr1` | [`u32`](api.md#u32) | 32-bit RGBA color of the top-right corner of the ellipse |
| `clr2` | [`u32`](api.md#u32) | 32-bit RGBA color of the bottom-left corner of the ellipse |
| `clr3` | [`u32`](api.md#u32) | 32-bit RGBA color of the bottom-right corner of the ellipse |

---

{#c2d_drawellipsesolid}

### C2D_DrawEllipseSolid

`static` `inline`

```cpp
static inline bool C2D_DrawEllipseSolid(float x, float y, float z, float w, float h, u32 clr)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:474

Draws a ellipse using the GPU (with a solid color).

:::note
Switching to and from "circle mode" internally requires an expensive state change. As such, the recommended usage of this feature is to draw all non-circular objects first, then draw all circular objects. 

:::

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | X coordinate of the top-left vertex of the ellipse |
| `y` | `float` | Y coordinate of the top-left vertex of the ellipse |
| `z` | `float` | Z coordinate (depth value) to draw the ellipse with |
| `w` | `float` | Width of the ellipse |
| `h` | `float` | Height of the ellipse |
| `clr` | [`u32`](api.md#u32) | 32-bit RGBA color of the ellipse |

---

{#c2d_drawcircle}

### C2D_DrawCircle

`static` `inline`

```cpp
static inline bool C2D_DrawCircle(float x, float y, float z, float radius, u32 clr0, u32 clr1, u32 clr2, u32 clr3)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:492

Draws a circle (an ellipse with identical width and height) using the GPU.

:::note
Switching to and from "circle mode" internally requires an expensive state change. As such, the recommended usage of this feature is to draw all non-circular objects first, then draw all circular objects. 

:::

#### Referenced by

- [`Drawing::C2D_DrawCircleSolid`](#c2d_drawcirclesolid)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | X coordinate of the center of the circle |
| `y` | `float` | Y coordinate of the center of the circle |
| `z` | `float` | Z coordinate (depth value) to draw the ellipse with |
| `radius` | `float` | Radius of the circle |
| `clr0` | [`u32`](api.md#u32) | 32-bit RGBA color of the top-left corner of the ellipse |
| `clr1` | [`u32`](api.md#u32) | 32-bit RGBA color of the top-right corner of the ellipse |
| `clr2` | [`u32`](api.md#u32) | 32-bit RGBA color of the bottom-left corner of the ellipse |
| `clr3` | [`u32`](api.md#u32) | 32-bit RGBA color of the bottom-right corner of the ellipse |

---

{#c2d_drawcirclesolid}

### C2D_DrawCircleSolid

`static` `inline`

```cpp
static inline bool C2D_DrawCircleSolid(float x, float y, float z, float radius, u32 clr)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:509

Draws a circle (an ellipse with identical width and height) using the GPU (with a solid color).

:::note
Switching to and from "circle mode" internally requires an expensive state change. As such, the recommended usage of this feature is to draw all non-circular objects first, then draw all circular objects. 

:::

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | X coordinate of the center of the circle |
| `y` | `float` | Y coordinate of the center of the circle |
| `z` | `float` | Z coordinate (depth value) to draw the ellipse with |
| `radius` | `float` | Radius of the circle |
| `clr` | [`u32`](api.md#u32) | 32-bit RGBA color of the ellipse |

