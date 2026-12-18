{#exheader_systeminfo}

# ExHeader_SystemInfo

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_SystemInfo
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:103

The savedata size and jump ID of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`savedata_size`](#savedata_size)  | Savedata size. |
| [`u64`](../api.md#u64) | [`jump_id`](#jump_id)  | Jump ID. |
| [`u8`](../api.md#u8) | [`reserved`](#reserved-7)  | Reserved. |

---

{#savedata_size}

### savedata_size

```cpp
u64 savedata_size
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:105

Savedata size.

---

{#jump_id}

### jump_id

```cpp
u64 jump_id
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:106

Jump ID.

---

{#reserved-7}

### reserved

```cpp
u8 reserved[0x30]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:107

Reserved.

