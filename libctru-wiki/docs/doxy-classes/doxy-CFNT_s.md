{#cfnt_s}

# CFNT_s

```cpp
#include <font.h>
```

```cpp
struct CFNT_s
```

Defined in C:/devkitPro/libctru/include/3ds/font.h:113

Font structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`signature`](#signature)  | Signature (CFNU). |
| [`u16`](api.md#u16) | [`endianness`](#endianness)  | Endianness constant (0xFEFF). |
| [`u16`](api.md#u16) | [`headerSize`](#headersize)  | Header size. |
| [`u32`](api.md#u32) | [`version`](#version-1)  | Format version. |
| [`u32`](api.md#u32) | [`fileSize`](#filesize)  | File size. |
| [`u32`](api.md#u32) | [`nBlocks`](#nblocks)  | Number of blocks. |
| [`FINF_s`](doxy-FINF_s.md#finf_s) | [`finf`](#finf)  | Font information. |

---

{#signature}

### signature

```cpp
u32 signature
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:115

Signature (CFNU).

---

{#endianness}

### endianness

```cpp
u16 endianness
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:116

Endianness constant (0xFEFF).

---

{#headersize}

### headerSize

```cpp
u16 headerSize
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/font.h:117

Header size.

---

{#version-1}

### version

```cpp
u32 version
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:118

Format version.

---

{#filesize}

### fileSize

```cpp
u32 fileSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:119

File size.

---

{#nblocks}

### nBlocks

```cpp
u32 nBlocks
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/font.h:120

Number of blocks.

---

{#finf}

### finf

```cpp
FINF_s finf
```

Type: [`FINF_s`](doxy-FINF_s.md#finf_s)

Defined in C:/devkitPro/libctru/include/3ds/font.h:122

Font information.

#### Referenced by

- `3ds/font.h::fontGetInfo`

