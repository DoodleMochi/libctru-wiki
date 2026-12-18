{#errf_exceptioninfo}

# ERRF_ExceptionInfo

```cpp
struct ERRF_ExceptionInfo
```

Defined in C:/devkitPro/libctru/include/3ds/errf.h:28

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`ERRF_ExceptionType`](api.md#errf_exceptiontype) | [`type`](#type-13)  | Type of the exception. One of the ERRF_EXCEPTION_* values. |
| [`u8`](api.md#u8) | [`reserved`](#reserved-8)  |  |
| [`u32`](api.md#u32) | [`fsr`](#fsr)  | ifsr (prefetch abort) / dfsr (data abort) |
| [`u32`](api.md#u32) | [`far`](#far)  | pc = ifar (prefetch abort) / dfar (data abort) |
| [`u32`](api.md#u32) | [`fpexc`](#fpexc-1)  |  |
| [`u32`](api.md#u32) | [`fpinst`](#fpinst)  |  |
| [`u32`](api.md#u32) | [`fpinst2`](#fpinst2)  |  |

---

{#type-13}

### type

```cpp
ERRF_ExceptionType type
```

Type: [`ERRF_ExceptionType`](api.md#errf_exceptiontype)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:29

Type of the exception. One of the ERRF_EXCEPTION_* values.

---

{#reserved-8}

### reserved

```cpp
u8 reserved[3]
```

Defined in C:/devkitPro/libctru/include/3ds/errf.h:30

---

{#fsr}

### fsr

```cpp
u32 fsr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:31

ifsr (prefetch abort) / dfsr (data abort)

---

{#far}

### far

```cpp
u32 far
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:32

pc = ifar (prefetch abort) / dfar (data abort)

---

{#fpexc-1}

### fpexc

```cpp
u32 fpexc
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:33

---

{#fpinst}

### fpinst

```cpp
u32 fpinst
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:34

---

{#fpinst2}

### fpinst2

```cpp
u32 fpinst2
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:35

