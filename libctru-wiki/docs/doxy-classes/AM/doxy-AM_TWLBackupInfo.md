{#am_twlbackupinfo}

# AM_TWLBackupInfo

```cpp
#include <am.h>
```

```cpp
struct AM_TWLBackupInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:99

Information about an exported DSiWare title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`titleId`](#titleid-4)  | Title ID of the exported title. |
| [`u16`](../api.md#u16) | [`groupId`](#groupid)  | Group ID (from the TMD). |
| [`u16`](../api.md#u16) | [`titleVersion`](#titleversion-1)  | Title version of the exported title. |
| [`u32`](../api.md#u32) | [`publicSaveSize`](#publicsavesize)  | public.sav size. |
| [`u32`](../api.md#u32) | [`privateSaveSize`](#privatesavesize)  | private.sav size. |
| [`u64`](../api.md#u64) | [`required_size`](#required_size)  | Total size (in bytes) required to install the exported title. |

---

{#titleid-4}

### titleId

```cpp
u64 titleId
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:101

Title ID of the exported title.

---

{#groupid}

### groupId

```cpp
u16 groupId
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:102

Group ID (from the TMD).

---

{#titleversion-1}

### titleVersion

```cpp
u16 titleVersion
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:103

Title version of the exported title.

---

{#publicsavesize}

### publicSaveSize

```cpp
u32 publicSaveSize
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:104

public.sav size.

---

{#privatesavesize}

### privateSaveSize

```cpp
u32 privateSaveSize
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:105

private.sav size.

---

{#required_size}

### required_size

```cpp
u64 required_size
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:106

Total size (in bytes) required to install the exported title.

