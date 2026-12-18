{#attachprocessevent}

# AttachProcessEvent

```cpp
#include <svc.h>
```

```cpp
struct AttachProcessEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:292

Event relating to the attachment of a process.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](api.md#u64) | [`program_id`](#program_id-1)  | ID of the program. |
| `char` | [`process_name`](#process_name)  | Name of the process. |
| [`u32`](api.md#u32) | [`process_id`](#process_id)  | ID of the process. |
| [`u32`](api.md#u32) | [`other_flags`](#other_flags)  | Always 0. |

---

{#program_id-1}

### program_id

```cpp
u64 program_id
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:293

ID of the program.

---

{#process_name}

### process_name

```cpp
char process_name[8]
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:294

Name of the process.

---

{#process_id}

### process_id

```cpp
u32 process_id
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:295

ID of the process.

---

{#other_flags}

### other_flags

```cpp
u32 other_flags
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:296

Always 0.

