{#encryptedapproachcontext}

# EncryptedApproachContext

```cpp
#include <frd.h>
```

```cpp
struct EncryptedApproachContext
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:163

Encrypted Approach Context structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`unknown0`](#unknown0-2)  |  |
| [`u8`](api.md#u8) | [`unknown1`](#unknown1-2)  |  |
| [`u8`](api.md#u8) | [`unknown2`](#unknown2-2)  |  |
| [`u8`](api.md#u8) | [`unknown3`](#unknown3-1)  |  |
| `struct EncryptedApproachContext::@363306006152160114373131342070263073122327162324` | [`nonce`](#nonce)  |  |
| [`ApproachContext`](doxy-ApproachContext.md#approachcontext) | [`encryptedPayload`](#encryptedpayload)  |  |
| [`u8`](api.md#u8) | [`ccmMac`](#ccmmac)  |  |

---

{#unknown0-2}

### unknown0

```cpp
u8 unknown0
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:165

---

{#unknown1-2}

### unknown1

```cpp
u8 unknown1
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:166

---

{#unknown2-2}

### unknown2

```cpp
u8 unknown2
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:167

---

{#unknown3-1}

### unknown3

```cpp
u8 unknown3
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:168

---

{#nonce}

### nonce

```cpp
struct EncryptedApproachContext::@363306006152160114373131342070263073122327162324 nonce
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:172

---

{#encryptedpayload}

### encryptedPayload

```cpp
ApproachContext encryptedPayload
```

Type: [`ApproachContext`](doxy-ApproachContext.md#approachcontext)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:173

---

{#ccmmac}

### ccmMac

```cpp
u8 ccmMac[16]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:174

