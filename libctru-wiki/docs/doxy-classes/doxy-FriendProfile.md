{#friendprofile-1}

# FriendProfile

```cpp
#include <frd.h>
```

```cpp
struct FriendProfile
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:56

Friend profile data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`Profile`](doxy-Profile.md#profile) | [`profile`](#profile-1)  | Base profile data of this friend. |
| [`GameKey`](doxy-GameKey.md#gamekey) | [`favoriteGame`](#favoritegame)  | Favorite game of this friend. |
| [`u32`](api.md#u32) | [`ncPrincipalId`](#ncprincipalid)  | NC PrincipalID of this friend. |
| `FriendComment` | [`personalMessage`](#personalmessage)  | Personal message (comment) of this friend. |
| [`u8`](api.md#u8) | [`pad`](#pad-3)  |  |
| [`s64`](api.md#s64) | [`lastOnlineTimestamp`](#lastonlinetimestamp)  | NEX timestamp of when this friend was last seen online. |

---

{#profile-1}

### profile

```cpp
Profile profile
```

Type: [`Profile`](doxy-Profile.md#profile)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:58

Base profile data of this friend.

---

{#favoritegame}

### favoriteGame

```cpp
GameKey favoriteGame
```

Type: [`GameKey`](doxy-GameKey.md#gamekey)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:59

Favorite game of this friend.

---

{#ncprincipalid}

### ncPrincipalId

```cpp
u32 ncPrincipalId
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:60

NC PrincipalID of this friend.

---

{#personalmessage}

### personalMessage

```cpp
FriendComment personalMessage
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:61

Personal message (comment) of this friend.

---

{#pad-3}

### pad

```cpp
u8 pad[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:62

---

{#lastonlinetimestamp}

### lastOnlineTimestamp

```cpp
s64 lastOnlineTimestamp
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:63

NEX timestamp of when this friend was last seen online.

