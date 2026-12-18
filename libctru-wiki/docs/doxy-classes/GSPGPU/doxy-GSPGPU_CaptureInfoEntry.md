{#gspgpu_captureinfoentry}

# GSPGPU_CaptureInfoEntry

```cpp
#include <gspgpu.h>
```

```cpp
struct GSPGPU_CaptureInfoEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:37

Capture info entry.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) * | [`framebuf0_vaddr`](#framebuf0_vaddr-1)  | Left framebuffer. |
| [`u32`](../api.md#u32) * | [`framebuf1_vaddr`](#framebuf1_vaddr-1)  | Right framebuffer. |
| [`u32`](../api.md#u32) | [`format`](#format-3)  | Framebuffer format. |
| [`u32`](../api.md#u32) | [`framebuf_widthbytesize`](#framebuf_widthbytesize-1)  | Framebuffer pitch. |

---

{#framebuf0_vaddr-1}

### framebuf0_vaddr

```cpp
u32 * framebuf0_vaddr
```

Type: [`u32`](../api.md#u32) *

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:39

Left framebuffer.

---

{#framebuf1_vaddr-1}

### framebuf1_vaddr

```cpp
u32 * framebuf1_vaddr
```

Type: [`u32`](../api.md#u32) *

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:40

Right framebuffer.

---

{#format-3}

### format

```cpp
u32 format
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:41

Framebuffer format.

---

{#framebuf_widthbytesize-1}

### framebuf_widthbytesize

```cpp
u32 framebuf_widthbytesize
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:42

Framebuffer pitch.

