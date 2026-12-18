{#accountaccesstoken}

# AccountAccessToken

```cpp
#include <act.h>
```

```cpp
struct AccountAccessToken
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:319

Account access token structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`state`](#state-2)  | [AccountAccessTokenState](api.md#accountaccesstokenstate) enum. |
| `char` | [`accessToken`](#accesstoken)  |  |
| `char` | [`refreshToken`](#refreshtoken)  |  |
| [`u8`](api.md#u8) | [`pad`](#pad-10)  |  |

---

{#state-2}

### state

```cpp
u8 state
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:321

[AccountAccessTokenState](api.md#accountaccesstokenstate) enum.

---

{#accesstoken}

### accessToken

```cpp
char accessToken[0x20+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:322

---

{#refreshtoken}

### refreshToken

```cpp
char refreshToken[0x28+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:323

---

{#pad-10}

### pad

```cpp
u8 pad
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:324

