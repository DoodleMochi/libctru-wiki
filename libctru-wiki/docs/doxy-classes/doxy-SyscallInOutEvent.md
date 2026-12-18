{#syscallinoutevent}

# SyscallInOutEvent

```cpp
#include <svc.h>
```

```cpp
struct SyscallInOutEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:401

Event relating to syscalls.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](api.md#u64) | [`clock_tick`](#clock_tick)  | Clock tick that the event occurred. |
| [`u32`](api.md#u32) | [`syscall`](#syscall-1)  | Syscall sent/received. |

---

{#clock_tick}

### clock_tick

```cpp
u64 clock_tick
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:402

Clock tick that the event occurred.

---

{#syscall-1}

### syscall

```cpp
u32 syscall
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:403

Syscall sent/received.

