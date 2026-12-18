{#fs_directoryentry}

# FS_DirectoryEntry

```cpp
#include <fs.h>
```

```cpp
struct FS_DirectoryEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:161

Directory entry.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](../api.md#u16) | [`name`](#name-3)  | UTF-16 directory name. |
| `char` | [`shortName`](#shortname)  | File name. |
| `char` | [`shortExt`](#shortext)  | File extension. |
| [`u8`](../api.md#u8) | [`valid`](#valid)  | Valid flag. (Always 1). |
| [`u8`](../api.md#u8) | [`reserved`](#reserved-5)  | Reserved. |
| [`u32`](../api.md#u32) | [`attributes`](#attributes-1)  | Attributes. |
| [`u64`](../api.md#u64) | [`fileSize`](#filesize-1)  | File size. |

---

{#name-3}

### name

```cpp
u16 name[0x106]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:163

UTF-16 directory name.

---

{#shortname}

### shortName

```cpp
char shortName[0x0A]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:164

File name.

---

{#shortext}

### shortExt

```cpp
char shortExt[0x04]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:165

File extension.

---

{#valid}

### valid

```cpp
u8 valid
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:166

Valid flag. (Always 1).

---

{#reserved-5}

### reserved

```cpp
u8 reserved
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:167

Reserved.

---

{#attributes-1}

### attributes

```cpp
u32 attributes
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:168

Attributes.

---

{#filesize-1}

### fileSize

```cpp
u64 fileSize
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:169

File size.

