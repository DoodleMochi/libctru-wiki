{#friendinfo}

# FriendInfo

```cpp
#include <frd.h>
```

```cpp
struct FriendInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:105

Friend info structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`FriendKey`](doxy-FriendKey.md#friendkey) | [`friendKey`](#friendkey-1)  | [FriendKey](doxy-FriendKey.md#friendkey) of this friend. |
| [`s64`](api.md#s64) | [`addedTimestamp`](#addedtimestamp)  | NEX timestamp of when this friend was added to the current user's friend list. |
| [`u8`](api.md#u8) | [`relationship`](#relationship)  | The type of the relationship with this friend. |
| [`u8`](api.md#u8) | [`pad`](#pad-1)  |  |
| [`FriendProfile`](doxy-FriendProfile.md#friendprofile-1) | [`friendProfile`](#friendprofile)  | Friend profile data of this friend. |
| `MiiScreenName` | [`screenName`](#screenname)  | The screen name of this friend. |
| [`u8`](api.md#u8) | [`characterSet`](#characterset)  | The character set used for the text parts of the data of this friend. |
| [`u8`](api.md#u8) | [`pad2`](#pad2-1)  |  |
| `FriendMii` | [`mii`](#mii)  | The Mii of this friend. |

---

{#friendkey-1}

### friendKey

```cpp
FriendKey friendKey
```

Type: [`FriendKey`](doxy-FriendKey.md#friendkey)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:107

[FriendKey](doxy-FriendKey.md#friendkey) of this friend.

---

{#addedtimestamp}

### addedTimestamp

```cpp
s64 addedTimestamp
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:108

NEX timestamp of when this friend was added to the current user's friend list.

---

{#relationship}

### relationship

```cpp
u8 relationship
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:109

The type of the relationship with this friend.

---

{#pad-1}

### pad

```cpp
u8 pad[7]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:110

---

{#friendprofile}

### friendProfile

```cpp
FriendProfile friendProfile
```

Type: [`FriendProfile`](doxy-FriendProfile.md#friendprofile-1)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:111

Friend profile data of this friend.

---

{#screenname}

### screenName

```cpp
MiiScreenName screenName
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:112

The screen name of this friend.

---

{#characterset}

### characterSet

```cpp
u8 characterSet
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:113

The character set used for the text parts of the data of this friend.

---

{#pad2-1}

### pad2

```cpp
u8 pad2
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:114

---

{#mii}

### mii

```cpp
FriendMii mii
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:115

The Mii of this friend.

