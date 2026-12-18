{#lightevent}

# LightEvent

```cpp
#include <synchronization.h>
```

```cpp
struct LightEvent
```

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:19

A light event.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s32`](api.md#s32) | [`state`](#state-1)  | State of the event: -2=cleared sticky, -1=cleared oneshot, 0=signaled oneshot, 1=signaled sticky. |
| [`LightLock`](api.md#lightlock) | [`lock`](#lock)  | Lock used for sticky timer operation. |

---

{#state-1}

### state

```cpp
s32 state
```

Type: [`s32`](api.md#s32)

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:21

State of the event: -2=cleared sticky, -1=cleared oneshot, 0=signaled oneshot, 1=signaled sticky.

---

{#lock}

### lock

```cpp
LightLock lock
```

Type: [`LightLock`](api.md#lightlock)

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:22

Lock used for sticky timer operation.

