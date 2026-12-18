{#debuggerbreakexceptionevent}

# DebuggerBreakExceptionEvent

```cpp
#include <svc.h>
```

```cpp
struct DebuggerBreakExceptionEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:379

Event relating to svcBreakDebugProcess.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s32`](api.md#s32) | [`thread_ids`](#thread_ids)  | IDs of the attached process's threads that were running on each core at the time of the svcBreakDebugProcess call, or -1 (only the first 2 values are meaningful on O3DS). |

---

{#thread_ids}

### thread_ids

```cpp
s32 thread_ids[4]
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:380

IDs of the attached process's threads that were running on each core at the time of the svcBreakDebugProcess call, or -1 (only the first 2 values are meaningful on O3DS).

