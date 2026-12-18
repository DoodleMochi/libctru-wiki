{#attachthreadevent}

# AttachThreadEvent

```cpp
#include <svc.h>
```

```cpp
struct AttachThreadEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:312

Event relating to the attachment of a thread.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`creator_thread_id`](#creator_thread_id)  | ID of the creating thread. |
| [`u32`](api.md#u32) | [`thread_local_storage`](#thread_local_storage)  | [Thread](api.md#thread) local storage. |
| [`u32`](api.md#u32) | [`entry_point`](#entry_point)  | Entry point of the thread. |

---

{#creator_thread_id}

### creator_thread_id

```cpp
u32 creator_thread_id
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:313

ID of the creating thread.

---

{#thread_local_storage}

### thread_local_storage

```cpp
u32 thread_local_storage
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:314

[Thread](api.md#thread) local storage.

---

{#entry_point}

### entry_point

```cpp
u32 entry_point
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:315

Entry point of the thread.

