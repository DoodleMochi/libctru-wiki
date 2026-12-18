{#am_pendingtitleinfo}

# AM_PendingTitleInfo

```cpp
struct AM_PendingTitleInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:69

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`titleId`](#titleid-5)  | The title's title ID. |
| [`u16`](../api.md#u16) | [`version`](#version-7)  | The title's title version. |
| [`u8`](../api.md#u8) | [`status`](#status-2)  | The title's installation status. [AM_TitleInstallStatus](../api.md#am_titleinstallstatus). |
| [`u32`](../api.md#u32) | [`titleType`](#titletype-1)  | The title's title type from the TMD. |
| [`u64`](../api.md#u64) | [`titleSize`](#titlesize)  | The amount of storage space (in bytes) the title takes up. |

---

{#titleid-5}

### titleId

```cpp
u64 titleId
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:71

The title's title ID.

---

{#version-7}

### version

```cpp
u16 version
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:72

The title's title version.

---

{#status-2}

### status

```cpp
u8 status
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:73

The title's installation status. [AM_TitleInstallStatus](../api.md#am_titleinstallstatus).

---

{#titletype-1}

### titleType

```cpp
u32 titleType
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:74

The title's title type from the TMD.

---

{#titlesize}

### titleSize

```cpp
u64 titleSize
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:75

The amount of storage space (in bytes) the title takes up.

