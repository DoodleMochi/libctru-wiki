{#am_internaltitlelocationinfo}

# AM_InternalTitleLocationInfo

```cpp
#include <am.h>
```

```cpp
struct AM_InternalTitleLocationInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:148

Contains internal information about a title's storage location.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`cmdFileId`](#cmdfileid)  | The ID of the currently active content metadata (CMD) file. |
| [`u32`](../api.md#u32) | [`saveFileId`](#savefileid)  | The ID of the currently active save data file. |
| [`u32`](../api.md#u32) | [`cmdFormatVersion`](#cmdformatversion)  | The format version of the currently active content metadata (CMD) file. |
| [`u32`](../api.md#u32) | [`reserved`](#reserved-14)  |  |

---

{#cmdfileid}

### cmdFileId

```cpp
u32 cmdFileId
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:150

The ID of the currently active content metadata (CMD) file.

---

{#savefileid}

### saveFileId

```cpp
u32 saveFileId
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:151

The ID of the currently active save data file.

---

{#cmdformatversion}

### cmdFormatVersion

```cpp
u32 cmdFormatVersion
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:152

The format version of the currently active content metadata (CMD) file.

---

{#reserved-14}

### reserved

```cpp
u32 reserved[5]
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:153

