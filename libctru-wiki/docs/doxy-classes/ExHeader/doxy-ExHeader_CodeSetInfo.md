{#exheader_codesetinfo}

# ExHeader_CodeSetInfo

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_CodeSetInfo
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:90

The name of a title and infomation about its section.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`name`](#name-4)  | Title name. |
| [`ExHeader_SystemInfoFlags`](doxy-ExHeader_SystemInfoFlags.md#exheader_systeminfoflags) | [`flags`](#flags-11)  | System info flags, see [ExHeader_SystemInfoFlags](doxy-ExHeader_SystemInfoFlags.md#exheader_systeminfoflags). |
| [`ExHeader_CodeSectionInfo`](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo) | [`text`](#text-1)  | .text section info, see [ExHeader_CodeSectionInfo](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo) |
| [`u32`](../api.md#u32) | [`stack_size`](#stack_size-1)  | Stack size. |
| [`ExHeader_CodeSectionInfo`](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo) | [`rodata`](#rodata)  | .rodata section info, see [ExHeader_CodeSectionInfo](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo) |
| [`u32`](../api.md#u32) | [`reserved`](#reserved-9)  | Reserved. |
| [`ExHeader_CodeSectionInfo`](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo) | [`data`](#data-12)  | .data section info, see [ExHeader_CodeSectionInfo](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo) |
| [`u32`](../api.md#u32) | [`bss_size`](#bss_size)  | .bss section size |

---

{#name-4}

### name

```cpp
char name[8]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:92

Title name.

---

{#flags-11}

### flags

```cpp
ExHeader_SystemInfoFlags flags
```

Type: [`ExHeader_SystemInfoFlags`](doxy-ExHeader_SystemInfoFlags.md#exheader_systeminfoflags)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:93

System info flags, see [ExHeader_SystemInfoFlags](doxy-ExHeader_SystemInfoFlags.md#exheader_systeminfoflags).

---

{#text-1}

### text

```cpp
ExHeader_CodeSectionInfo text
```

Type: [`ExHeader_CodeSectionInfo`](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:94

.text section info, see [ExHeader_CodeSectionInfo](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo)

---

{#stack_size-1}

### stack_size

```cpp
u32 stack_size
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:95

Stack size.

---

{#rodata}

### rodata

```cpp
ExHeader_CodeSectionInfo rodata
```

Type: [`ExHeader_CodeSectionInfo`](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:96

.rodata section info, see [ExHeader_CodeSectionInfo](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo)

---

{#reserved-9}

### reserved

```cpp
u32 reserved
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:97

Reserved.

---

{#data-12}

### data

```cpp
ExHeader_CodeSectionInfo data
```

Type: [`ExHeader_CodeSectionInfo`](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:98

.data section info, see [ExHeader_CodeSectionInfo](doxy-ExHeader_CodeSectionInfo.md#exheader_codesectioninfo)

---

{#bss_size}

### bss_size

```cpp
u32 bss_size
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:99

.bss section size

