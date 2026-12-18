{#am_contentinfo}

# AM_ContentInfo

```cpp
#include <am.h>
```

```cpp
struct AM_ContentInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:137

Contains information about a title's content.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](../api.md#u16) | [`index`](#index-2)  | Content index from the TMD. |
| [`u16`](../api.md#u16) | [`type`](#type-8)  | Content flags from the TMD. [AM_ContentTypeFlags](../api.md#am_contenttypeflags). |
| [`u32`](../api.md#u32) | [`contentId`](#contentid)  | Content ID from the TMD. |
| [`u64`](../api.md#u64) | [`size`](#size-8)  | Size of the content in the title. |
| [`u8`](../api.md#u8) | [`flags`](#flags-7)  | [AM_ContentInfoFlags](../api.md#am_contentinfoflags) |
| [`u8`](../api.md#u8) | [`padding`](#padding-5)  | Padding. |

---

{#index-2}

### index

```cpp
u16 index
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:139

Content index from the TMD.

---

{#type-8}

### type

```cpp
u16 type
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:140

Content flags from the TMD. [AM_ContentTypeFlags](../api.md#am_contenttypeflags).

---

{#contentid}

### contentId

```cpp
u32 contentId
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:141

Content ID from the TMD.

---

{#size-8}

### size

```cpp
u64 size
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:142

Size of the content in the title.

---

{#flags-7}

### flags

```cpp
u8 flags
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:143

[AM_ContentInfoFlags](../api.md#am_contentinfoflags)

---

{#padding-5}

### padding

```cpp
u8 padding[7]
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:144

Padding.

