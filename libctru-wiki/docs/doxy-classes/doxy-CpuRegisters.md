{#cpuregisters}

# CpuRegisters

```cpp
#include <types.h>
```

```cpp
struct CpuRegisters
```

Defined in C:/devkitPro/libctru/include/3ds/types.h:63

Structure representing CPU registers.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`r`](#r-2)  | r0-r12. |
| [`u32`](api.md#u32) | [`sp`](#sp)  | sp. |
| [`u32`](api.md#u32) | [`lr`](#lr)  | lr. |
| [`u32`](api.md#u32) | [`pc`](#pc)  | pc. May need to be adjusted. |
| [`u32`](api.md#u32) | [`cpsr`](#cpsr)  | cpsr. |

---

{#r-2}

### r

```cpp
u32 r[13]
```

Defined in C:/devkitPro/libctru/include/3ds/types.h:64

r0-r12.

---

{#sp}

### sp

```cpp
u32 sp
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/types.h:65

sp.

---

{#lr}

### lr

```cpp
u32 lr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/types.h:66

lr.

---

{#pc}

### pc

```cpp
u32 pc
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/types.h:67

pc. May need to be adjusted.

---

{#cpsr}

### cpsr

```cpp
u32 cpsr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/types.h:68

cpsr.

