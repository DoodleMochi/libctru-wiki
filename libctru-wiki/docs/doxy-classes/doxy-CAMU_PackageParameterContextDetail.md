{#camu_packageparametercontextdetail}

# CAMU_PackageParameterContextDetail

```cpp
#include <cam.h>
```

```cpp
struct CAMU_PackageParameterContextDetail
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:235

Batch camera configuration for use with a context and with detailed size information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`camera`](#camera-2)  | Selected camera. |
| [`u8`](api.md#u8) | [`context`](#context-1)  | [CAMU_Context](api.md#camu_context) Selected context. |
| [`u8`](api.md#u8) | [`flip`](#flip-2)  | [CAMU_Flip](api.md#camu_flip) Camera image flip mode. |
| [`u8`](api.md#u8) | [`effect`](#effect-1)  | [CAMU_Effect](api.md#camu_effect) Camera image special effects. |
| [`s16`](api.md#s16) | [`width`](#width-8)  | Image width. |
| [`s16`](api.md#s16) | [`height`](#height-5)  | Image height. |
| [`s16`](api.md#s16) | [`cropX0`](#cropx0)  | First crop point X. |
| [`s16`](api.md#s16) | [`cropY0`](#cropy0)  | First crop point Y. |
| [`s16`](api.md#s16) | [`cropX1`](#cropx1)  | Second crop point X. |
| [`s16`](api.md#s16) | [`cropY1`](#cropy1)  | Second crop point Y. |

---

{#camera-2}

### camera

```cpp
u8 camera
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:236

Selected camera.

---

{#context-1}

### context

```cpp
u8 context
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:237

[CAMU_Context](api.md#camu_context) Selected context.

---

{#flip-2}

### flip

```cpp
u8 flip
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:238

[CAMU_Flip](api.md#camu_flip) Camera image flip mode.

---

{#effect-1}

### effect

```cpp
u8 effect
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:239

[CAMU_Effect](api.md#camu_effect) Camera image special effects.

---

{#width-8}

### width

```cpp
s16 width
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:240

Image width.

---

{#height-5}

### height

```cpp
s16 height
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:241

Image height.

---

{#cropx0}

### cropX0

```cpp
s16 cropX0
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:242

First crop point X.

---

{#cropy0}

### cropY0

```cpp
s16 cropY0
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:243

First crop point Y.

---

{#cropx1}

### cropX1

```cpp
s16 cropX1
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:244

Second crop point X.

---

{#cropy1}

### cropY1

```cpp
s16 cropY1
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:245

Second crop point Y.

