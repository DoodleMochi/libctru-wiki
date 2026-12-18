{#tex3ds_subtexture}

# Tex3DS_SubTexture

```cpp
#include <tex3ds.h>
```

```cpp
struct Tex3DS_SubTexture
```

Defined in C:/devkitPro/libctru/include/tex3ds.h:43

Subtexture.

:::note
If top < bottom, the subtexture is rotated 1/4 revolution counter-clockwise 

:::

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`width`](#width-7)  | Sub-texture width (pixels). |
| [`u16`](api.md#u16) | [`height`](#height-4)  | Sub-texture height (pixels). |
| `float` | [`left`](#left-3)  | Left u-coordinate. |
| `float` | [`top`](#top-3)  | Top v-coordinate. |
| `float` | [`right`](#right-2)  | Right u-coordinate. |
| `float` | [`bottom`](#bottom-3)  | Bottom v-coordinate. |

---

{#width-7}

### width

```cpp
u16 width
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/tex3ds.h:45

Sub-texture width (pixels).

---

{#height-4}

### height

```cpp
u16 height
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/tex3ds.h:46

Sub-texture height (pixels).

---

{#left-3}

### left

```cpp
float left
```

Defined in C:/devkitPro/libctru/include/tex3ds.h:47

Left u-coordinate.

#### Referenced by

- [`tex3ds.h::Tex3DS_SubTextureBottomLeft`](api.md#tex3ds_subtexturebottomleft)
- [`tex3ds.h::Tex3DS_SubTextureTopLeft`](api.md#tex3ds_subtexturetopleft)

---

{#top-3}

### top

```cpp
float top
```

Defined in C:/devkitPro/libctru/include/tex3ds.h:48

Top v-coordinate.

#### Referenced by

- [`tex3ds.h::Tex3DS_SubTextureRotated`](api.md#tex3ds_subtexturerotated)
- [`tex3ds.h::Tex3DS_SubTextureTopLeft`](api.md#tex3ds_subtexturetopleft)
- [`tex3ds.h::Tex3DS_SubTextureTopRight`](api.md#tex3ds_subtexturetopright)

---

{#right-2}

### right

```cpp
float right
```

Defined in C:/devkitPro/libctru/include/tex3ds.h:49

Right u-coordinate.

#### Referenced by

- [`tex3ds.h::Tex3DS_SubTextureBottomRight`](api.md#tex3ds_subtexturebottomright)
- [`tex3ds.h::Tex3DS_SubTextureTopRight`](api.md#tex3ds_subtexturetopright)

---

{#bottom-3}

### bottom

```cpp
float bottom
```

Defined in C:/devkitPro/libctru/include/tex3ds.h:50

Bottom v-coordinate.

#### Referenced by

- [`tex3ds.h::Tex3DS_SubTextureBottomLeft`](api.md#tex3ds_subtexturebottomleft)
- [`tex3ds.h::Tex3DS_SubTextureBottomRight`](api.md#tex3ds_subtexturebottomright)
- [`tex3ds.h::Tex3DS_SubTextureRotated`](api.md#tex3ds_subtexturerotated)

