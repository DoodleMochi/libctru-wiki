{#nim_titleconfig}

# NIM_TitleConfig

```cpp
#include <nim.h>
```

```cpp
struct NIM_TitleConfig
```

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:44

Input configuration for NIM download/installation tasks.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](api.md#u64) | [`titleId`](#titleid-3)  | Title ID. |
| [`u32`](api.md#u32) | [`version`](#version-6)  | Title version. |
| [`u32`](api.md#u32) | [`unknown_0`](#unknown_0)  | Always 0. |
| [`u8`](api.md#u8) | [`ratingAge`](#ratingage)  | Age for the HOME Menu parental controls. |
| [`u8`](api.md#u8) | [`mediaType`](#mediatype-2)  | Media type, see [FS_MediaType](api.md#fs_mediatype) enum. |
| [`u8`](api.md#u8) | [`padding`](#padding-8)  | Padding. |
| [`u32`](api.md#u32) | [`unknown_1`](#unknown_1)  | Unknown input, seems to be always 0. |

---

{#titleid-3}

### titleId

```cpp
u64 titleId
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:46

Title ID.

---

{#version-6}

### version

```cpp
u32 version
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:47

Title version.

---

{#unknown_0}

### unknown_0

```cpp
u32 unknown_0
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:48

Always 0.

---

{#ratingage}

### ratingAge

```cpp
u8 ratingAge
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:49

Age for the HOME Menu parental controls.

---

{#mediatype-2}

### mediaType

```cpp
u8 mediaType
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:50

Media type, see [FS_MediaType](api.md#fs_mediatype) enum.

---

{#padding-8}

### padding

```cpp
u8 padding[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:51

Padding.

---

{#unknown_1}

### unknown_1

```cpp
u32 unknown_1
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:52

Unknown input, seems to be always 0.

