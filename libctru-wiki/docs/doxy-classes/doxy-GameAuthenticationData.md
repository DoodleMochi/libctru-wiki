{#gameauthenticationdata}

# GameAuthenticationData

```cpp
#include <frd.h>
```

```cpp
struct GameAuthenticationData
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:127

Game Authentication Data structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`nascResult`](#nascresult-1)  | NASC result code for the LOGIN operation. |
| [`u32`](api.md#u32) | [`httpStatusCode`](#httpstatuscode-1)  | HTTP status code for the NASC LOGIN operation. |
| `char` | [`serverAddress`](#serveraddress)  | Address of the game server. |
| [`u16`](api.md#u16) | [`serverPort`](#serverport-1)  | Port of the game server. |
| [`u8`](api.md#u8) | [`pad`](#pad-12)  |  |
| `char` | [`authToken`](#authtoken)  | Game server authentication token. |
| [`u64`](api.md#u64) | [`serverTime`](#servertime-1)  | NEX timestamp for current server time. |

---

{#nascresult-1}

### nascResult

```cpp
u32 nascResult
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:129

NASC result code for the LOGIN operation.

---

{#httpstatuscode-1}

### httpStatusCode

```cpp
u32 httpStatusCode
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:130

HTTP status code for the NASC LOGIN operation.

---

{#serveraddress}

### serverAddress

```cpp
char serverAddress[0x20]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:131

Address of the game server.

---

{#serverport-1}

### serverPort

```cpp
u16 serverPort
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:132

Port of the game server.

---

{#pad-12}

### pad

```cpp
u8 pad[6]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:133

---

{#authtoken}

### authToken

```cpp
char authToken[0x100]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:134

Game server authentication token.

---

{#servertime-1}

### serverTime

```cpp
u64 serverTime
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:135

NEX timestamp for current server time.

