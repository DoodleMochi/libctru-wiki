{#ostimeref_s}

# osTimeRef_s

```cpp
#include <os.h>
```

```cpp
struct osTimeRef_s
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:102

Time reference information struct (filled in by PTM).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](api.md#u64) | [`value_ms`](#value_ms)  | Milliseconds elapsed since January 1900 when this structure was last updated. |
| [`u64`](api.md#u64) | [`value_tick`](#value_tick)  | System ticks elapsed since boot when this structure was last updated. |
| [`s64`](api.md#s64) | [`sysclock_hz`](#sysclock_hz)  | System clock frequency in Hz adjusted using RTC measurements (usually around [SYSCLOCK_ARM11](api.md#sysclock_arm11)). |
| [`s64`](api.md#s64) | [`drift_ms`](#drift_ms)  | Measured time drift of the system clock (according to the RTC) in milliseconds since the last update. |

---

{#value_ms}

### value_ms

```cpp
u64 value_ms
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:104

Milliseconds elapsed since January 1900 when this structure was last updated.

---

{#value_tick}

### value_tick

```cpp
u64 value_tick
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:105

System ticks elapsed since boot when this structure was last updated.

---

{#sysclock_hz}

### sysclock_hz

```cpp
s64 sysclock_hz
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:106

System clock frequency in Hz adjusted using RTC measurements (usually around [SYSCLOCK_ARM11](api.md#sysclock_arm11)).

---

{#drift_ms}

### drift_ms

```cpp
s64 drift_ms
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:107

Measured time drift of the system clock (according to the RTC) in milliseconds since the last update.

