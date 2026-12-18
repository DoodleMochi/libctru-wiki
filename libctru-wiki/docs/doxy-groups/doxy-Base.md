{#basicfunctions}

# Basic functions

## Functions

| Return | Name | Description |
|--------|------|-------------|
| `bool` | [`C2D_Init`](#c2d_init)  | Initialize citro2d. |
| `void` | [`C2D_Fini`](#c2d_fini)  | Deinitialize citro2d. |
| `void` | [`C2D_Prepare`](#c2d_prepare)  | Prepares the GPU for rendering 2D content. |
| `void` | [`C2D_Flush`](#c2d_flush)  | Ensures all 2D objects so far have been drawn. |
| `void` | [`C2D_SceneSize`](#c2d_scenesize)  | Configures the size of the 2D scene. |
| `void` | [`C2D_SceneTarget`](#c2d_scenetarget) `static` `inline` | Configures the size of the 2D scene to match that of the specified render target. |
| `void` | [`C2D_ViewReset`](#c2d_viewreset)  | Resets the model transformation matrix. |
| `void` | [`C2D_ViewSave`](#c2d_viewsave)  | Saves the current model transformation matrix. |
| `void` | [`C2D_ViewRestore`](#c2d_viewrestore)  | Restores a previously saved model transformation matrix. |
| `void` | [`C2D_ViewTranslate`](#c2d_viewtranslate)  | Translates everything drawn via the model matrix. |
| `void` | [`C2D_ViewRotate`](#c2d_viewrotate)  | Rotates everything drawn via the model matrix. |
| `void` | [`C2D_ViewRotateDegrees`](#c2d_viewrotatedegrees) `static` `inline` | Rotates everything drawn via the model matrix. |
| `void` | [`C2D_ViewShear`](#c2d_viewshear)  | Shears everything drawn via the model matrix. |
| `void` | [`C2D_ViewScale`](#c2d_viewscale)  | Scales everything drawn via the model matrix. |
| `C3D_RenderTarget *` | [`C2D_CreateScreenTarget`](#c2d_createscreentarget)  | Helper function to create a render target for a screen. |
| `void` | [`C2D_TargetClear`](#c2d_targetclear)  | Helper function to clear a rendertarget using the specified color. |
| `void` | [`C2D_SceneBegin`](#c2d_scenebegin) `static` `inline` | Helper function to begin drawing a 2D scene on a render target. |

---

{#c2d_init}

### C2D_Init

```cpp
bool C2D_Init(size_t maxObjects)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:208

Initialize citro2d.

:::note
Pass C2D_DEFAULT_MAX_OBJECTS as a starting point. 

:::

#### Returns
true on success, false on failure

#### Referenced by

- [`Base::C2D_Init`](#c2d_init)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `maxObjects` | `size_t` | Maximum number of 2D objects that can be drawn per frame. |

---

{#c2d_fini}

### C2D_Fini

```cpp
void C2D_Fini(void)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:211

Deinitialize citro2d.

#### Referenced by

- [`Base::C2D_Fini`](#c2d_fini)

---

{#c2d_prepare}

### C2D_Prepare

```cpp
void C2D_Prepare(void)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:216

Prepares the GPU for rendering 2D content.

:::note
This needs to be done only once in the program if citro2d is the sole user of the GPU. 

:::

#### Referenced by

- [`Base::C2D_Prepare`](#c2d_prepare)

---

{#c2d_flush}

### C2D_Flush

```cpp
void C2D_Flush(void)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:219

Ensures all 2D objects so far have been drawn.

#### Referenced by

- [`Base::C2D_Flush`](#c2d_flush)
- [`Base::C2D_SceneBegin`](#c2d_scenebegin)

---

{#c2d_scenesize}

### C2D_SceneSize

```cpp
void C2D_SceneSize(u32 width, u32 height, bool tilt)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:226

Configures the size of the 2D scene.

#### Referenced by

- [`Base::C2D_SceneSize`](#c2d_scenesize)
- [`Base::C2D_SceneTarget`](#c2d_scenetarget)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `width` | [`u32`](api.md#u32) | The width of the scene, in pixels. |
| `height` | [`u32`](api.md#u32) | The height of the scene, in pixels. |
| `tilt` | `bool` | Whether the scene is tilted like the 3DS's sideways screens. |

---

{#c2d_scenetarget}

### C2D_SceneTarget

`static` `inline`

```cpp
static inline void C2D_SceneTarget(C3D_RenderTarget * target)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:231

Configures the size of the 2D scene to match that of the specified render target.

#### Referenced by

- [`Base::C2D_SceneBegin`](#c2d_scenebegin)
- [`Base::C2D_SceneTarget`](#c2d_scenetarget)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `target` | `C3D_RenderTarget *` | Render target |

---

{#c2d_viewreset}

### C2D_ViewReset

```cpp
void C2D_ViewReset(void)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:237

Resets the model transformation matrix.

#### Referenced by

- [`Base::C2D_ViewReset`](#c2d_viewreset)

---

{#c2d_viewsave}

### C2D_ViewSave

```cpp
void C2D_ViewSave(C3D_Mtx * matrix)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:242

Saves the current model transformation matrix.

#### Referenced by

- [`Base::C2D_ViewSave`](#c2d_viewsave)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `matrix` | [`C3D_Mtx`](doxy-math_support.md#c3d_mtx) * | Pointer to save the current matrix to |

---

{#c2d_viewrestore}

### C2D_ViewRestore

```cpp
void C2D_ViewRestore(const C3D_Mtx * matrix)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:247

Restores a previously saved model transformation matrix.

#### Referenced by

- [`Base::C2D_ViewRestore`](#c2d_viewrestore)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `matrix` | const [`C3D_Mtx`](doxy-math_support.md#c3d_mtx) * | Pointer to matrix to restor |

---

{#c2d_viewtranslate}

### C2D_ViewTranslate

```cpp
void C2D_ViewTranslate(float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:253

Translates everything drawn via the model matrix.

#### Referenced by

- [`Base::C2D_ViewTranslate`](#c2d_viewtranslate)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | Translation in the x direction |
| `y` | `float` | Translation in the y direction |

---

{#c2d_viewrotate}

### C2D_ViewRotate

```cpp
void C2D_ViewRotate(float rotation)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:258

Rotates everything drawn via the model matrix.

#### Referenced by

- [`Base::C2D_ViewRotate`](#c2d_viewrotate)
- [`Base::C2D_ViewRotateDegrees`](#c2d_viewrotatedegrees)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rotation` | `float` | Rotation in the counterclockwise direction in radians |

---

{#c2d_viewrotatedegrees}

### C2D_ViewRotateDegrees

`static` `inline`

```cpp
static inline void C2D_ViewRotateDegrees(float rotation)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:263

Rotates everything drawn via the model matrix.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `rotation` | `float` | Rotation in the counterclockwise direction in degrees |

---

{#c2d_viewshear}

### C2D_ViewShear

```cpp
void C2D_ViewShear(float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:272

Shears everything drawn via the model matrix.

#### Referenced by

- [`Base::C2D_ViewShear`](#c2d_viewshear)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | Shear factor in the x direction |
| `y` | `float` | Shear factor in the y direction |

---

{#c2d_viewscale}

### C2D_ViewScale

```cpp
void C2D_ViewScale(float x, float y)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:278

Scales everything drawn via the model matrix.

#### Referenced by

- [`Base::C2D_ViewScale`](#c2d_viewscale)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | `float` | Scale factor in the x direction |
| `y` | `float` | Scale factor in the y direction |

---

{#c2d_createscreentarget}

### C2D_CreateScreenTarget

```cpp
C3D_RenderTarget * C2D_CreateScreenTarget(gfxScreen_t screen, gfx3dSide_t side)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:285

Helper function to create a render target for a screen.

#### Returns
citro3d render target object

#### Referenced by

- [`Base::C2D_CreateScreenTarget`](#c2d_createscreentarget)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `screen` | [`gfxScreen_t`](api.md#gfxscreen_t) | Screen (GFX_TOP or GFX_BOTTOM) |
| `side` | [`gfx3dSide_t`](api.md#gfx3dside_t) | Side (GFX_LEFT or GFX_RIGHT) |

---

{#c2d_targetclear}

### C2D_TargetClear

```cpp
void C2D_TargetClear(C3D_RenderTarget * target, u32 color)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:291

Helper function to clear a rendertarget using the specified color.

#### Referenced by

- [`Base::C2D_TargetClear`](#c2d_targetclear)

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `target` | `C3D_RenderTarget *` | Render target to clear |
| `color` | [`u32`](api.md#u32) | 32-bit RGBA color value to fill the target with |

---

{#c2d_scenebegin}

### C2D_SceneBegin

`static` `inline`

```cpp
static inline void C2D_SceneBegin(C3D_RenderTarget * target)
```

Defined in C:/devkitPro/libctru/include/c2d/base.h:296

Helper function to begin drawing a 2D scene on a render target.

#### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `target` | `C3D_RenderTarget *` | Render target to draw the 2D scene to |

