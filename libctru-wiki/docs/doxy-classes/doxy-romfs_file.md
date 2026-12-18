{#romfs_file}

# romfs_file

```cpp
#include <romfs.h>
```

```cpp
struct romfs_file
```

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:38

RomFS file.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`parent`](#parent-1)  | Offset of the parent directory. |
| [`u32`](api.md#u32) | [`sibling`](#sibling-1)  | Offset of the next sibling file. |
| [`u64`](api.md#u64) | [`dataOff`](#dataoff)  | Offset of the file's data. |
| [`u64`](api.md#u64) | [`dataSize`](#datasize)  | Length of the file's data. |
| [`u32`](api.md#u32) | [`nextHash`](#nexthash-1)  | File hash table pointer. |
| [`u32`](api.md#u32) | [`nameLen`](#namelen-1)  | Name length. |
| [`u16`](api.md#u16) | [`name`](#name-1)  | Name. (UTF-16). |

---

{#parent-1}

### parent

```cpp
u32 parent
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:40

Offset of the parent directory.

---

{#sibling-1}

### sibling

```cpp
u32 sibling
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:41

Offset of the next sibling file.

---

{#dataoff}

### dataOff

```cpp
u64 dataOff
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:42

Offset of the file's data.

---

{#datasize}

### dataSize

```cpp
u64 dataSize
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:43

Length of the file's data.

---

{#nexthash-1}

### nextHash

```cpp
u32 nextHash
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:44

File hash table pointer.

---

{#namelen-1}

### nameLen

```cpp
u32 nameLen
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:45

Name length.

---

{#name-1}

### name

```cpp
u16 name[]
```

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:46

Name. (UTF-16).

