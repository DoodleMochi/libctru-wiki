{#gspgpu_perflogentry}

# GSPGPU_PerfLogEntry

```cpp
#include <gspgpu.h>
```

```cpp
struct GSPGPU_PerfLogEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:76

GSPGPU performance log entry.

Use the lastDurationUs field when benchmarking single GPU operations, this is usally meant for 3D library writers.

Use the difference between two totalDurationUs when using a GPU library (e.g. citro3d), as there can be multiple GPU operations (e.g. P3D, PPF) per render pass, or per frame, and so on. Don't use totalDurationUs as-is (rather, take the difference as just described), because it can overflow.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`lastDurationUs`](#lastdurationus)  | Duration of the last corresponding PICA200 operation (time between op is started and IRQ is received). |
| [`u32`](../api.md#u32) | [`totalDurationUs`](#totaldurationus)  | Sum of lastDurationUs for the corresponding PICA200 operation. Can overflow. |

---

{#lastdurationus}

### lastDurationUs

```cpp
u32 lastDurationUs
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:78

Duration of the last corresponding PICA200 operation (time between op is started and IRQ is received).

---

{#totaldurationus}

### totalDurationUs

```cpp
u32 totalDurationUs
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/gspgpu.h:79

Sum of lastDurationUs for the corresponding PICA200 operation. Can overflow.

