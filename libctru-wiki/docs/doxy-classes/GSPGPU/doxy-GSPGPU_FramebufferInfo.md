{#gspgpu_framebufferinfo}

# GSPGPU_FramebufferInfo

```cpp
#include <gspgpu.h>
```

```cpp
struct GSPGPU_FramebufferInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:15

Framebuffer information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`active_framebuf`](#active_framebuf)  | Active framebuffer. (0 = first, 1 = second). |
| [`u32`](../api.md#u32) * | [`framebuf0_vaddr`](#framebuf0_vaddr)  | Framebuffer virtual address, for the main screen this is the 3D left framebuffer. |
| [`u32`](../api.md#u32) * | [`framebuf1_vaddr`](#framebuf1_vaddr)  | For the main screen: 3D right framebuffer address. |
| [`u32`](../api.md#u32) | [`framebuf_widthbytesize`](#framebuf_widthbytesize)  | Value for 0x1EF00X90, controls framebuffer width. |
| [`u32`](../api.md#u32) | [`format`](#format-2)  | Framebuffer format, this [u16](../api.md#u16) is written to the low [u16](../api.md#u16) for LCD register 0x1EF00X70. |
| [`u32`](../api.md#u32) | [`framebuf_dispselect`](#framebuf_dispselect)  | Value for 0x1EF00X78, controls which framebuffer is displayed. |
| [`u32`](../api.md#u32) | [`unk`](#unk-1)  | Unknown. |

---

{#active_framebuf}

### active_framebuf

```cpp
u32 active_framebuf
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:17

Active framebuffer. (0 = first, 1 = second).

---

{#framebuf0_vaddr}

### framebuf0_vaddr

```cpp
u32 * framebuf0_vaddr
```

Type: [`u32`](../api.md#u32) *

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:18

Framebuffer virtual address, for the main screen this is the 3D left framebuffer.

---

{#framebuf1_vaddr}

### framebuf1_vaddr

```cpp
u32 * framebuf1_vaddr
```

Type: [`u32`](../api.md#u32) *

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:19

For the main screen: 3D right framebuffer address.

---

{#framebuf_widthbytesize}

### framebuf_widthbytesize

```cpp
u32 framebuf_widthbytesize
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:20

Value for 0x1EF00X90, controls framebuffer width.

---

{#format-2}

### format

```cpp
u32 format
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:21

Framebuffer format, this [u16](../api.md#u16) is written to the low [u16](../api.md#u16) for LCD register 0x1EF00X70.

---

{#framebuf_dispselect}

### framebuf_dispselect

```cpp
u32 framebuf_dispselect
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:22

Value for 0x1EF00X78, controls which framebuffer is displayed.

---

{#unk-1}

### unk

```cpp
u32 unk
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:23

Unknown.

