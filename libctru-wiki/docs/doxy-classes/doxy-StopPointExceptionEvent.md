{#stoppointexceptionevent}

# StopPointExceptionEvent

```cpp
#include <svc.h>
```

```cpp
struct StopPointExceptionEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:366

Event relating to stop points.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `StopPointType` | [`type`](#type-15)  | Stop point type, see StopPointType. |
| [`u32`](api.md#u32) | [`fault_information`](#fault_information-1)  | FAR for Watchpoints, otherwise 0. |

---

{#type-15}

### type

```cpp
StopPointType type
```

Type: `StopPointType`

Defined in C:/devkitPro/libctru/include/3ds/svc.h:367

Stop point type, see StopPointType.

---

{#fault_information-1}

### fault_information

```cpp
u32 fault_information
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:368

FAR for Watchpoints, otherwise 0.

