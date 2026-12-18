{#exheader_arm11systemlocalcapabilities}

# ExHeader_Arm11SystemLocalCapabilities

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_Arm11SystemLocalCapabilities
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:146

The ARM11 system-local capabilities of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`title_id`](#title_id)  | Title ID. |
| [`ExHeader_Arm11CoreInfo`](doxy-ExHeader_Arm11CoreInfo.md#exheader_arm11coreinfo) | [`core_info`](#core_info)  | Core info, see [ExHeader_Arm11CoreInfo](doxy-ExHeader_Arm11CoreInfo.md#exheader_arm11coreinfo). |
| [`u16`](../api.md#u16) | [`reslimits`](#reslimits)  | Resource limit descriptors, only "CpuTime" (first byte) sems to be used. |
| [`ExHeader_Arm11StorageInfo`](doxy-ExHeader_Arm11StorageInfo.md#exheader_arm11storageinfo) | [`storage_info`](#storage_info)  | Storage info, see [ExHeader_Arm11StorageInfo](doxy-ExHeader_Arm11StorageInfo.md#exheader_arm11storageinfo). |
| `char` | [`service_access`](#service_access)  | List of the services the title has access to. Limited to 32 prior to system version 9.3. |
| [`u8`](../api.md#u8) | [`reserved`](#reserved-17)  | Reserved. |
| [`ResourceLimitCategory`](../api.md#resourcelimitcategory) | [`reslimit_category`](#reslimit_category)  | Resource limit category, see [ExHeader_Arm11SystemLocalCapabilities](#exheader_arm11systemlocalcapabilities). |

---

{#title_id}

### title_id

```cpp
u64 title_id
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:148

Title ID.

---

{#core_info}

### core_info

```cpp
ExHeader_Arm11CoreInfo core_info
```

Type: [`ExHeader_Arm11CoreInfo`](doxy-ExHeader_Arm11CoreInfo.md#exheader_arm11coreinfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:149

Core info, see [ExHeader_Arm11CoreInfo](doxy-ExHeader_Arm11CoreInfo.md#exheader_arm11coreinfo).

---

{#reslimits}

### reslimits

```cpp
u16 reslimits[16]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:150

Resource limit descriptors, only "CpuTime" (first byte) sems to be used.

---

{#storage_info}

### storage_info

```cpp
ExHeader_Arm11StorageInfo storage_info
```

Type: [`ExHeader_Arm11StorageInfo`](doxy-ExHeader_Arm11StorageInfo.md#exheader_arm11storageinfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:151

Storage info, see [ExHeader_Arm11StorageInfo](doxy-ExHeader_Arm11StorageInfo.md#exheader_arm11storageinfo).

---

{#service_access}

### service_access

```cpp
char service_access[34][8]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:152

List of the services the title has access to. Limited to 32 prior to system version 9.3.

---

{#reserved-17}

### reserved

```cpp
u8 reserved[15]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:153

Reserved.

---

{#reslimit_category}

### reslimit_category

```cpp
ResourceLimitCategory reslimit_category
```

Type: [`ResourceLimitCategory`](../api.md#resourcelimitcategory)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:154

Resource limit category, see [ExHeader_Arm11SystemLocalCapabilities](#exheader_arm11systemlocalcapabilities).

