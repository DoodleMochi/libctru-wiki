{#am_titleinfo}

# AM_TitleInfo

```cpp
#include <am.h>
```

```cpp
struct AM_TitleInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:10

Contains basic information about a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`titleID`](#titleid-1)  | The title's ID. |
| [`u64`](../api.md#u64) | [`size`](#size-5)  | The title's installed size. |
| [`u16`](../api.md#u16) | [`version`](#version-4)  | The title's version. |
| [`u32`](../api.md#u32) | [`titleType`](#titletype)  | The title's type from the TMD. |

---

{#titleid-1}

### titleID

```cpp
u64 titleID
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:12

The title's ID.

---

{#size-5}

### size

```cpp
u64 size
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:13

The title's installed size.

---

{#version-4}

### version

```cpp
u16 version
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:14

The title's version.

---

{#titletype}

### titleType

```cpp
u32 titleType
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:15

The title's type from the TMD.

