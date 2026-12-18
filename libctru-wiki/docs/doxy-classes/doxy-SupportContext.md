{#supportcontext}

# SupportContext

```cpp
#include <act.h>
```

```cpp
struct SupportContext
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:237

Support Context structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `AccountId` | [`accountId`](#accountid-1)  | Account ID of the account. |
| [`u8`](api.md#u8) | [`pad`](#pad-5)  |  |
| [`u32`](api.md#u32) | [`serialNumber`](#serialnumber-1)  | Serial number of the console (only digits). |
| [`u32`](api.md#u32) | [`principalId`](#principalid-2)  |  |
| [`u16`](api.md#u16) | [`randomNumber`](#randomnumber)  | Random number based on the principalId and serialNumber. |
| [`u8`](api.md#u8) | [`pad2`](#pad2-3)  |  |

---

{#accountid-1}

### accountId

```cpp
AccountId accountId
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:239

Account ID of the account.

---

{#pad-5}

### pad

```cpp
u8 pad[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:240

---

{#serialnumber-1}

### serialNumber

```cpp
u32 serialNumber
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:241

Serial number of the console (only digits).

---

{#principalid-2}

### principalId

```cpp
u32 principalId
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:242

---

{#randomnumber}

### randomNumber

```cpp
u16 randomNumber
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:243

Random number based on the principalId and serialNumber.

---

{#pad2-3}

### pad2

```cpp
u8 pad2[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:244

