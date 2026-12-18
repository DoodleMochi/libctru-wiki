{#faultexceptionevent}

# FaultExceptionEvent

```cpp
#include <svc.h>
```

```cpp
struct FaultExceptionEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:354

Event relating to fault exceptions (CPU exceptions other than stop points and undefined syscalls).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`fault_information`](#fault_information)  | FAR (for DATA ABORT / UNALIGNED DATA ACCESS), attempted syscall or 0. |

---

{#fault_information}

### fault_information

```cpp
u32 fault_information
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:355

FAR (for DATA ABORT / UNALIGNED DATA ACCESS), attempted syscall or 0.

