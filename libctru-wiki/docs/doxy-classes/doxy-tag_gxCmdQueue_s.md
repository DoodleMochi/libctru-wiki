{#tag_gxcmdqueue_s}

# tag_gxCmdQueue_s

```cpp
#include <gx.h>
```

```cpp
struct tag_gxCmdQueue_s
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:83

GX command queue structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`gxCmdEntry_s`](doxy-gxCmdEntry_s.md#gxcmdentry_s) * | [`entries`](#entries-1)  | Pointer to array of GX command entries. |
| [`u16`](api.md#u16) | [`maxEntries`](#maxentries)  | Capacity of the command array. |
| [`u16`](api.md#u16) | [`numEntries`](#numentries-1)  | Number of commands in the queue. |
| [`u16`](api.md#u16) | [`curEntry`](#curentry)  | Index of the first pending command to be submitted to GX. |
| [`u16`](api.md#u16) | [`lastEntry`](#lastentry)  | Number of commands completed by GX. |
| `void(*)` | [`callback`](#callback-3)  | User callback. |
| `void *` | [`user`](#user)  | Data for user callback. |

---

{#entries-1}

### entries

```cpp
gxCmdEntry_s * entries
```

Type: [`gxCmdEntry_s`](doxy-gxCmdEntry_s.md#gxcmdentry_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:85

Pointer to array of GX command entries.

---

{#maxentries}

### maxEntries

```cpp
u16 maxEntries
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:86

Capacity of the command array.

---

{#numentries-1}

### numEntries

```cpp
u16 numEntries
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:87

Number of commands in the queue.

---

{#curentry}

### curEntry

```cpp
u16 curEntry
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:88

Index of the first pending command to be submitted to GX.

---

{#lastentry}

### lastEntry

```cpp
u16 lastEntry
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:89

Number of commands completed by GX.

---

{#callback-3}

### callback

```cpp
void(*) callback(struct tag_gxCmdQueue_s *)
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:90

User callback.

#### Referenced by

- [`gx.h::gxCmdQueueSetCallback`](api.md#gxcmdqueuesetcallback)

---

{#user}

### user

```cpp
void * user
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/gx.h:91

Data for user callback.

#### Referenced by

- [`gx.h::gxCmdQueueSetCallback`](api.md#gxcmdqueuesetcallback)

