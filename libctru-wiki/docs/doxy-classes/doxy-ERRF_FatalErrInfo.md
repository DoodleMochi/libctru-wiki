{#errf_fatalerrinfo}

# ERRF_FatalErrInfo

```cpp
struct ERRF_FatalErrInfo
```

Defined in C:/devkitPro/libctru/include/3ds/errf.h:43

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`ERRF_ErrType`](api.md#errf_errtype) | [`type`](#type-14)  | Type, one of the ERRF_ERRTYPE_* enum. |
| [`u8`](api.md#u8) | [`revHigh`](#revhigh)  | High revison ID. |
| [`u16`](api.md#u16) | [`revLow`](#revlow)  | Low revision ID. |
| [`u32`](api.md#u32) | [`resCode`](#rescode)  | [Result](api.md#result-1) code. |
| [`u32`](api.md#u32) | [`pcAddr`](#pcaddr)  | PC address at exception. |
| [`u32`](api.md#u32) | [`procId`](#procid)  | Process ID of the caller. |
| [`u64`](api.md#u64) | [`titleId`](#titleid-6)  | Title ID of the caller. |
| [`u64`](api.md#u64) | [`appTitleId`](#apptitleid)  | Title ID of the running application. |
| `union ERRF_FatalErrInfo::@070011235032243276324022033235241205076233067054` | [`data`](#data-11)  | The different types of data for errors. |

---

{#type-14}

### type

```cpp
ERRF_ErrType type
```

Type: [`ERRF_ErrType`](api.md#errf_errtype)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:44

Type, one of the ERRF_ERRTYPE_* enum.

---

{#revhigh}

### revHigh

```cpp
u8 revHigh
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:45

High revison ID.

---

{#revlow}

### revLow

```cpp
u16 revLow
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:46

Low revision ID.

---

{#rescode}

### resCode

```cpp
u32 resCode
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:47

[Result](api.md#result-1) code.

---

{#pcaddr}

### pcAddr

```cpp
u32 pcAddr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:48

PC address at exception.

---

{#procid}

### procId

```cpp
u32 procId
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:49

Process ID of the caller.

---

{#titleid-6}

### titleId

```cpp
u64 titleId
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:50

Title ID of the caller.

---

{#apptitleid}

### appTitleId

```cpp
u64 appTitleId
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:51

Title ID of the running application.

---

{#data-11}

### data

```cpp
union ERRF_FatalErrInfo::@070011235032243276324022033235241205076233067054 data
```

Defined in C:/devkitPro/libctru/include/3ds/errf.h:55

The different types of data for errors.

