{#tickcounter}

# TickCounter

```cpp
#include <os.h>
```

```cpp
struct TickCounter
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:135

Tick counter.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](api.md#u64) | [`elapsed`](#elapsed)  | Elapsed CPU ticks between measurements. |
| [`u64`](api.md#u64) | [`reference`](#reference)  | Point in time used as reference. |

---

{#elapsed}

### elapsed

```cpp
u64 elapsed
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:137

Elapsed CPU ticks between measurements.

#### Referenced by

- [`os.h::osTickCounterUpdate`](api.md#ostickcounterupdate)

---

{#reference}

### reference

```cpp
u64 reference
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:138

Point in time used as reference.

#### Referenced by

- [`os.h::osTickCounterStart`](api.md#ostickcounterstart)
- [`os.h::osTickCounterUpdate`](api.md#ostickcounterupdate)

