{#am_importcontentcontext}

# AM_ImportContentContext

```cpp
struct AM_ImportContentContext
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:82

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`contentId`](#contentid-1)  | Content ID (from the TMD) of this content. |
| [`u16`](../api.md#u16) | [`contentIndex`](#contentindex)  | Content index (from the TMD) of this content. |
| [`u8`](../api.md#u8) | [`status`](#status-3)  | Installation status of this content. [AM_ContentInstallStatus](../api.md#am_contentinstallstatus). |
| [`u64`](../api.md#u64) | [`size`](#size-13)  | Total size of this content. |
| [`u64`](../api.md#u64) | [`currentInstallOffset`](#currentinstalloffset)  | Current installation offset for this content. |

---

{#contentid-1}

### contentId

```cpp
u32 contentId
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:84

Content ID (from the TMD) of this content.

---

{#contentindex}

### contentIndex

```cpp
u16 contentIndex
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:85

Content index (from the TMD) of this content.

---

{#status-3}

### status

```cpp
u8 status
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:86

Installation status of this content. [AM_ContentInstallStatus](../api.md#am_contentinstallstatus).

---

{#size-13}

### size

```cpp
u64 size
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:87

Total size of this content.

---

{#currentinstalloffset}

### currentInstallOffset

```cpp
u64 currentInstallOffset
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:88

Current installation offset for this content.

