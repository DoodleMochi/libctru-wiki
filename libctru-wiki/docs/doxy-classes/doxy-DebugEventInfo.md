{#debugeventinfo}

# DebugEventInfo

```cpp
#include <svc.h>
```

```cpp
struct DebugEventInfo
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:438

Information about a debug event.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `DebugEventType` | [`type`](#type-7)  | Type of event. See DebugEventType. |
| [`u32`](api.md#u32) | [`thread_id`](#thread_id)  | ID of the thread. |
| [`u32`](api.md#u32) | [`flags`](#flags-6)  | Flags. Bit0 means that svcContinueDebugEvent needs to be called for this event (except for EXIT PROCESS events, where this flag is disregarded). |
| [`u8`](api.md#u8) | [`remnants`](#remnants)  | Always 0. |
| `union DebugEventInfo::@045154334372353361117215064050263342267121347374` | [`@113141232022364026172030372276025144125326344155`](#113141232022364026172030372276025144125326344155)  |  |

---

{#type-7}

### type

```cpp
DebugEventType type
```

Type: `DebugEventType`

Defined in C:/devkitPro/libctru/include/3ds/svc.h:439

Type of event. See DebugEventType.

---

{#thread_id}

### thread_id

```cpp
u32 thread_id
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:440

ID of the thread.

---

{#flags-6}

### flags

```cpp
u32 flags
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:441

Flags. Bit0 means that svcContinueDebugEvent needs to be called for this event (except for EXIT PROCESS events, where this flag is disregarded).

---

{#remnants}

### remnants

```cpp
u8 remnants[4]
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:442

Always 0.

---

{#113141232022364026172030372276025144125326344155}

### @113141232022364026172030372276025144125326344155

```cpp
union DebugEventInfo::@045154334372353361117215064050263342267121347374 @113141232022364026172030372276025144125326344155
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:454

