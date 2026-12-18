{#gspgpu_perflog}

# GSPGPU_PerfLog

```cpp
#include <gspgpu.h>
```

```cpp
struct GSPGPU_PerfLog
```

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:83

GSPGPU performance log.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`GSPGPU_PerfLogEntry`](doxy-GSPGPU_PerfLogEntry.md#gspgpu_perflogentry) | [`entries`](#entries-2)  | Performance log entries (one per operation/"event"). |

---

{#entries-2}

### entries

```cpp
GSPGPU_PerfLogEntry entries[GSPGPU_EVENT_MAX]
```

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:85

Performance log entries (one per operation/"event").

