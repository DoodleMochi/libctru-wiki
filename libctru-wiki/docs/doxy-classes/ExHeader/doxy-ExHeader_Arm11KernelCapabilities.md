{#exheader_arm11kernelcapabilities}

# ExHeader_Arm11KernelCapabilities

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_Arm11KernelCapabilities
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:158

The ARM11 kernel capabilities of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`descriptors`](#descriptors-1)  | ARM11 kernel descriptors, see 3dbrew. |
| [`u8`](../api.md#u8) | [`reserved`](#reserved-15)  | Reserved. |

---

{#descriptors-1}

### descriptors

```cpp
u32 descriptors[28]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:160

ARM11 kernel descriptors, see 3dbrew.

---

{#reserved-15}

### reserved

```cpp
u8 reserved[16]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:161

Reserved.

