{#psrsacontext}

# psRSAContext

```cpp
#include <ps.h>
```

```cpp
struct psRSAContext
```

Defined in C:/devkitPro/libctru/include/3ds/services/ps.h:34

RSA context.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`modulo`](#modulo)  |  |
| [`u8`](api.md#u8) | [`exponent`](#exponent)  |  |
| [`u32`](api.md#u32) | [`rsa_bitsize`](#rsa_bitsize)  |  |
| [`u8`](api.md#u8) | [`is_full_exponent`](#is_full_exponent)  |  |
| [`u8`](api.md#u8) | [`padding`](#padding-4)  |  |

---

{#modulo}

### modulo

```cpp
u8 modulo[0x100]
```

Defined in C:/devkitPro/libctru/include/3ds/services/ps.h:35

---

{#exponent}

### exponent

```cpp
u8 exponent[0x100]
```

Defined in C:/devkitPro/libctru/include/3ds/services/ps.h:36

---

{#rsa_bitsize}

### rsa_bitsize

```cpp
u32 rsa_bitsize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/ps.h:37

---

{#is_full_exponent}

### is_full_exponent

```cpp
u8 is_full_exponent
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/ps.h:38

---

{#padding-4}

### padding

```cpp
u8 padding[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/ps.h:39

