{#archive_dir_t}

# archive_dir_t

```cpp
#include <archive.h>
```

```cpp
struct archive_dir_t
```

Defined in C:/devkitPro/libctru/include/3ds/archive.h:15

Open directory struct

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`magic`](#magic)  |  |
| [`Handle`](api.md#handle) | [`fd`](#fd-1)  | "arch" |
| `ssize_t` | [`index`](#index)  | CTRU handle |
| `size_t` | [`size`](#size-4)  | Current entry index |
| [`FS_DirectoryEntry`](FS/doxy-FS_DirectoryEntry.md#fs_directoryentry) | [`entry_data`](#entry_data)  | Current batch size |

---

{#magic}

### magic

```cpp
u32 magic
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/archive.h:17

---

{#fd-1}

### fd

```cpp
Handle fd
```

Type: [`Handle`](api.md#handle)

Defined in C:/devkitPro/libctru/include/3ds/archive.h:18

"arch"

---

{#index}

### index

```cpp
ssize_t index
```

Defined in C:/devkitPro/libctru/include/3ds/archive.h:19

CTRU handle

---

{#size-4}

### size

```cpp
size_t size
```

Defined in C:/devkitPro/libctru/include/3ds/archive.h:20

Current entry index

---

{#entry_data}

### entry_data

```cpp
FS_DirectoryEntry entry_data[32]
```

Defined in C:/devkitPro/libctru/include/3ds/archive.h:21

Current batch size

