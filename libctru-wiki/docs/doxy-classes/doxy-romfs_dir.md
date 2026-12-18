{#romfs_dir}

# romfs_dir

```cpp
#include <romfs.h>
```

```cpp
struct romfs_dir
```

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:26

RomFS directory.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`parent`](#parent)  | Offset of the parent directory. |
| [`u32`](api.md#u32) | [`sibling`](#sibling)  | Offset of the next sibling directory. |
| [`u32`](api.md#u32) | [`childDir`](#childdir)  | Offset of the first child directory. |
| [`u32`](api.md#u32) | [`childFile`](#childfile)  | Offset of the first file. |
| [`u32`](api.md#u32) | [`nextHash`](#nexthash)  | Directory hash table pointer. |
| [`u32`](api.md#u32) | [`nameLen`](#namelen)  | Name length. |
| [`u16`](api.md#u16) | [`name`](#name)  | Name. (UTF-16). |

---

{#parent}

### parent

```cpp
u32 parent
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:28

Offset of the parent directory.

---

{#sibling}

### sibling

```cpp
u32 sibling
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:29

Offset of the next sibling directory.

---

{#childdir}

### childDir

```cpp
u32 childDir
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:30

Offset of the first child directory.

---

{#childfile}

### childFile

```cpp
u32 childFile
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:31

Offset of the first file.

---

{#nexthash}

### nextHash

```cpp
u32 nextHash
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:32

Directory hash table pointer.

---

{#namelen}

### nameLen

```cpp
u32 nameLen
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:33

Name length.

---

{#name}

### name

```cpp
u16 name[]
```

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:34

Name. (UTF-16).

