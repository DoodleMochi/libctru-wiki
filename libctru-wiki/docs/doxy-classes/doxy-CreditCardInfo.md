{#creditcardinfo}

# CreditCardInfo

```cpp
#include <act.h>
```

```cpp
struct CreditCardInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:276

Credit Card Info structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`cardType`](#cardtype)  |  |
| `char` | [`cardNumber`](#cardnumber)  |  |
| `char` | [`securityCode`](#securitycode)  |  |
| [`u8`](api.md#u8) | [`expirationMonth`](#expirationmonth)  |  |
| [`u8`](api.md#u8) | [`expirationYear`](#expirationyear)  |  |
| `char` | [`postalCode`](#postalcode)  |  |
| `AccountMailAddress` | [`mailAddress`](#mailaddress)  |  |

---

{#cardtype}

### cardType

```cpp
u8 cardType
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:278

---

{#cardnumber}

### cardNumber

```cpp
char cardNumber[0x10+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:279

---

{#securitycode}

### securityCode

```cpp
char securityCode[3+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:280

---

{#expirationmonth}

### expirationMonth

```cpp
u8 expirationMonth
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:281

---

{#expirationyear}

### expirationYear

```cpp
u8 expirationYear
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:282

---

{#postalcode}

### postalCode

```cpp
char postalCode[6+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:283

---

{#mailaddress}

### mailAddress

```cpp
AccountMailAddress mailAddress
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:284

