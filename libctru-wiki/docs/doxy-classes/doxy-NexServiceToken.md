{#nexservicetoken}

# NexServiceToken

```cpp
#include <act.h>
```

```cpp
struct NexServiceToken
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:264

NEX service token structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`serviceToken`](#servicetoken)  |  |
| [`u8`](api.md#u8) | [`pad`](#pad-8)  |  |
| `char` | [`password`](#password)  |  |
| [`u8`](api.md#u8) | [`pad2`](#pad2-5)  |  |
| `char` | [`serverHost`](#serverhost)  |  |
| [`u16`](api.md#u16) | [`serverPort`](#serverport)  |  |
| [`u8`](api.md#u8) | [`pad3`](#pad3-1)  |  |

---

{#servicetoken}

### serviceToken

```cpp
char serviceToken[0x200+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:266

---

{#pad-8}

### pad

```cpp
u8 pad[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:267

---

{#password}

### password

```cpp
char password[0x40+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:268

---

{#pad2-5}

### pad2

```cpp
u8 pad2[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:269

---

{#serverhost}

### serverHost

```cpp
char serverHost[0x10]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:270

---

{#serverport}

### serverPort

```cpp
u16 serverPort
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:271

---

{#pad3-1}

### pad3

```cpp
u8 pad3[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:272

