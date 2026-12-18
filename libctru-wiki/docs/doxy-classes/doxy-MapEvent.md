{#mapevent}

# MapEvent

```cpp
#include <svc.h>
```

```cpp
struct MapEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:413

Event relating to the mapping of memory.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`mapped_addr`](#mapped_addr)  | Mapped address. |
| [`u32`](api.md#u32) | [`mapped_size`](#mapped_size)  | Mapped size. |
| `MemPerm` | [`memperm`](#memperm)  | Memory permissions. See MemPerm. |
| `MemState` | [`memstate`](#memstate)  | Memory state. See MemState. |

---

{#mapped_addr}

### mapped_addr

```cpp
u32 mapped_addr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:414

Mapped address.

---

{#mapped_size}

### mapped_size

```cpp
u32 mapped_size
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:415

Mapped size.

---

{#memperm}

### memperm

```cpp
MemPerm memperm
```

Type: `MemPerm`

Defined in C:/devkitPro/libctru/include/3ds/svc.h:416

Memory permissions. See MemPerm.

---

{#memstate}

### memstate

```cpp
MemState memstate
```

Type: `MemState`

Defined in C:/devkitPro/libctru/include/3ds/svc.h:417

Memory state. See MemState.

