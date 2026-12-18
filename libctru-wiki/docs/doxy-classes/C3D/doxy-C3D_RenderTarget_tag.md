{#c3d_rendertarget_tag}

# C3D_RenderTarget_tag

```cpp
struct C3D_RenderTarget_tag
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:6

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `C3D_RenderTarget *` | [`next`](#next-5)  |  |
| `C3D_RenderTarget *` | [`prev`](#prev)  |  |
| [`C3D_FrameBuf`](doxy-C3D_FrameBuf.md#c3d_framebuf) | [`frameBuf`](#framebuf)  |  |
| `bool` | [`used`](#used)  |  |
| `bool` | [`ownsColor`](#ownscolor)  |  |
| `bool` | [`ownsDepth`](#ownsdepth)  |  |
| `bool` | [`linked`](#linked)  |  |
| [`gfxScreen_t`](../api.md#gfxscreen_t) | [`screen`](#screen)  |  |
| [`gfx3dSide_t`](../api.md#gfx3dside_t) | [`side`](#side)  |  |
| [`u32`](../api.md#u32) | [`transferFlags`](#transferflags)  |  |

---

{#next-5}

### next

```cpp
C3D_RenderTarget * next
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:8

---

{#prev}

### prev

```cpp
C3D_RenderTarget * prev
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:8

---

{#framebuf}

### frameBuf

```cpp
C3D_FrameBuf frameBuf
```

Type: [`C3D_FrameBuf`](doxy-C3D_FrameBuf.md#c3d_framebuf)

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:9

---

{#used}

### used

```cpp
bool used
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:11

---

{#ownscolor}

### ownsColor

```cpp
bool ownsColor
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:12

---

{#ownsdepth}

### ownsDepth

```cpp
bool ownsDepth
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:12

---

{#linked}

### linked

```cpp
bool linked
```

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:14

---

{#screen}

### screen

```cpp
gfxScreen_t screen
```

Type: [`gfxScreen_t`](../api.md#gfxscreen_t)

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:15

---

{#side}

### side

```cpp
gfx3dSide_t side
```

Type: [`gfx3dSide_t`](../api.md#gfx3dside_t)

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:16

---

{#transferflags}

### transferFlags

```cpp
u32 transferFlags
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/c3d/renderqueue.h:17

