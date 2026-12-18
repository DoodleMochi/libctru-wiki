{#exheader_arm9accesscontrol}

# ExHeader_Arm9AccessControl

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_Arm9AccessControl
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:165

The ARM9 access control of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`descriptors`](#descriptors)  | Process9 FS descriptors, see 3dbrew. |
| [`u8`](../api.md#u8) | [`descriptor_version`](#descriptor_version)  | Descriptor version. |

---

{#descriptors}

### descriptors

```cpp
u8 descriptors[15]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:167

Process9 FS descriptors, see 3dbrew.

---

{#descriptor_version}

### descriptor_version

```cpp
u8 descriptor_version
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:168

Descriptor version.

