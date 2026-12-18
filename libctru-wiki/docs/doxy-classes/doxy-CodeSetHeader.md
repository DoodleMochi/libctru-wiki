{#codesetheader}

# CodeSetHeader

```cpp
#include <svc.h>
```

```cpp
struct CodeSetHeader
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:498

Information on address space for process. All sizes are in pages (0x1000 bytes).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`name`](#name-2)  | ASCII name of codeset. |
| [`u16`](api.md#u16) | [`version`](#version-3)  | Version field of codeset (unused). |
| [`u16`](api.md#u16) | [`padding`](#padding-3)  | Padding. |
| [`u32`](api.md#u32) | [`text_addr`](#text_addr)  | .text start address |
| [`u32`](api.md#u32) | [`text_size`](#text_size)  | .text number of pages |
| [`u32`](api.md#u32) | [`ro_addr`](#ro_addr)  | .rodata start address |
| [`u32`](api.md#u32) | [`ro_size`](#ro_size)  | .rodata number of pages |
| [`u32`](api.md#u32) | [`rw_addr`](#rw_addr)  | .data, .bss start address |
| [`u32`](api.md#u32) | [`rw_size`](#rw_size)  | .data number of pages |
| [`u32`](api.md#u32) | [`text_size_total`](#text_size_total)  | total pages for .text (aligned) |
| [`u32`](api.md#u32) | [`ro_size_total`](#ro_size_total)  | total pages for .rodata (aligned) |
| [`u32`](api.md#u32) | [`rw_size_total`](#rw_size_total)  | total pages for .data, .bss (aligned) |
| [`u32`](api.md#u32) | [`padding2`](#padding2)  | Padding. |
| [`u64`](api.md#u64) | [`program_id`](#program_id)  | Program ID. |

---

{#name-2}

### name

```cpp
u8 name[8]
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:499

ASCII name of codeset.

---

{#version-3}

### version

```cpp
u16 version
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:500

Version field of codeset (unused).

---

{#padding-3}

### padding

```cpp
u16 padding[3]
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:501

Padding.

---

{#text_addr}

### text_addr

```cpp
u32 text_addr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:502

.text start address

---

{#text_size}

### text_size

```cpp
u32 text_size
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:503

.text number of pages

---

{#ro_addr}

### ro_addr

```cpp
u32 ro_addr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:504

.rodata start address

---

{#ro_size}

### ro_size

```cpp
u32 ro_size
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:505

.rodata number of pages

---

{#rw_addr}

### rw_addr

```cpp
u32 rw_addr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:506

.data, .bss start address

---

{#rw_size}

### rw_size

```cpp
u32 rw_size
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:507

.data number of pages

---

{#text_size_total}

### text_size_total

```cpp
u32 text_size_total
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:508

total pages for .text (aligned)

---

{#ro_size_total}

### ro_size_total

```cpp
u32 ro_size_total
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:509

total pages for .rodata (aligned)

---

{#rw_size_total}

### rw_size_total

```cpp
u32 rw_size_total
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:510

total pages for .data, .bss (aligned)

---

{#padding2}

### padding2

```cpp
u32 padding2
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:511

Padding.

---

{#program_id}

### program_id

```cpp
u64 program_id
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:512

Program ID.

