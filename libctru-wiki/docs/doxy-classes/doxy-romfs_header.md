{#romfs_header}

# romfs_header

```cpp
#include <romfs.h>
```

```cpp
struct romfs_header
```

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:11

RomFS header.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`headerSize`](#headersize-1)  | Size of the header. |
| [`u32`](api.md#u32) | [`dirHashTableOff`](#dirhashtableoff)  | Offset of the directory hash table. |
| [`u32`](api.md#u32) | [`dirHashTableSize`](#dirhashtablesize)  | Size of the directory hash table. |
| [`u32`](api.md#u32) | [`dirTableOff`](#dirtableoff)  | Offset of the directory table. |
| [`u32`](api.md#u32) | [`dirTableSize`](#dirtablesize)  | Size of the directory table. |
| [`u32`](api.md#u32) | [`fileHashTableOff`](#filehashtableoff)  | Offset of the file hash table. |
| [`u32`](api.md#u32) | [`fileHashTableSize`](#filehashtablesize)  | Size of the file hash table. |
| [`u32`](api.md#u32) | [`fileTableOff`](#filetableoff)  | Offset of the file table. |
| [`u32`](api.md#u32) | [`fileTableSize`](#filetablesize)  | Size of the file table. |
| [`u32`](api.md#u32) | [`fileDataOff`](#filedataoff)  | Offset of the file data. |

---

{#headersize-1}

### headerSize

```cpp
u32 headerSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:13

Size of the header.

---

{#dirhashtableoff}

### dirHashTableOff

```cpp
u32 dirHashTableOff
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:14

Offset of the directory hash table.

---

{#dirhashtablesize}

### dirHashTableSize

```cpp
u32 dirHashTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:15

Size of the directory hash table.

---

{#dirtableoff}

### dirTableOff

```cpp
u32 dirTableOff
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:16

Offset of the directory table.

---

{#dirtablesize}

### dirTableSize

```cpp
u32 dirTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:17

Size of the directory table.

---

{#filehashtableoff}

### fileHashTableOff

```cpp
u32 fileHashTableOff
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:18

Offset of the file hash table.

---

{#filehashtablesize}

### fileHashTableSize

```cpp
u32 fileHashTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:19

Size of the file hash table.

---

{#filetableoff}

### fileTableOff

```cpp
u32 fileTableOff
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:20

Offset of the file table.

---

{#filetablesize}

### fileTableSize

```cpp
u32 fileTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:21

Size of the file table.

---

{#filedataoff}

### fileDataOff

```cpp
u32 fileDataOff
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/romfs.h:22

Offset of the file data.

