{#exheader_arm11storageinfo}

# ExHeader_Arm11StorageInfo

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_Arm11StorageInfo
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:119

The ARM11 filesystem info of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`extdata_id`](#extdata_id)  | Extdata ID. |
| [`u32`](../api.md#u32) | [`system_savedata_ids`](#system_savedata_ids)  | IDs of the system savedata accessible by the title. |
| [`u64`](../api.md#u64) | [`accessible_savedata_ids`](#accessible_savedata_ids)  | IDs of the savedata accessible by the title, 20 bits each, followed by "Use other variation savedata". |
| [`u32`](../api.md#u32) | [`fs_access_info`](#fs_access_info)  | FS access flags. |
| [`u32`](../api.md#u32) | [`reserved`](#reserved-13)  | Reserved. |
| `bool` | [`no_romfs`](#no_romfs)  | Don't use any RomFS. |
| `bool` | [`use_extended_savedata_access`](#use_extended_savedata_access)  | Use the "extdata_id" field to store 3 additional accessible savedata IDs. |

---

{#extdata_id}

### extdata_id

```cpp
u64 extdata_id
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:121

Extdata ID.

---

{#system_savedata_ids}

### system_savedata_ids

```cpp
u32 system_savedata_ids[2]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:122

IDs of the system savedata accessible by the title.

---

{#accessible_savedata_ids}

### accessible_savedata_ids

```cpp
u64 accessible_savedata_ids
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:123

IDs of the savedata accessible by the title, 20 bits each, followed by "Use other variation savedata".

---

{#fs_access_info}

### fs_access_info

```cpp
u32 fs_access_info
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:124

FS access flags.

---

{#reserved-13}

### reserved

```cpp
u32 reserved
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:125

Reserved.

---

{#no_romfs}

### no_romfs

```cpp
bool no_romfs
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:126

Don't use any RomFS.

---

{#use_extended_savedata_access}

### use_extended_savedata_access

```cpp
bool use_extended_savedata_access
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:127

Use the "extdata_id" field to store 3 additional accessible savedata IDs.

