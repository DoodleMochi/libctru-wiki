{#decryptedapproachcontext}

# DecryptedApproachContext

```cpp
#include <frd.h>
```

```cpp
struct DecryptedApproachContext
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:178

Decrypted Approach Context structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`unknown0`](#unknown0-1)  |  |
| [`u8`](api.md#u8) | [`unknown1`](#unknown1-1)  |  |
| [`u8`](api.md#u8) | [`unknown2`](#unknown2-1)  |  |
| [`u8`](api.md#u8) | [`unknown3`](#unknown3)  |  |
| `bool` | [`hasMii`](#hasmii-1)  | Whether or not this friend has a Mii. |
| `bool` | [`profanityFlag`](#profanityflag-1)  |  |
| [`u8`](api.md#u8) | [`characterSet`](#characterset-2)  | Character set for text data. |
| [`u8`](api.md#u8) | [`pad`](#pad-13)  |  |
| [`FriendKey`](doxy-FriendKey.md#friendkey) | [`friendKey`](#friendkey-2)  | Friend key of this friend. |
| [`FriendProfile`](doxy-FriendProfile.md#friendprofile-1) | [`friendProfile`](#friendprofile-3)  | Friend profile of this friend. |
| `FriendMii` | [`mii`](#mii-4)  | Mii data of this friend. |
| `MiiScreenName` | [`screenName`](#screenname-3)  | UTF-16 screen name of this friend. |
| [`u8`](api.md#u8) | [`reserved`](#reserved-10)  |  |

---

{#unknown0-1}

### unknown0

```cpp
u8 unknown0
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:180

---

{#unknown1-1}

### unknown1

```cpp
u8 unknown1
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:181

---

{#unknown2-1}

### unknown2

```cpp
u8 unknown2
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:182

---

{#unknown3}

### unknown3

```cpp
u8 unknown3
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:183

---

{#hasmii-1}

### hasMii

```cpp
bool hasMii
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:184

Whether or not this friend has a Mii.

---

{#profanityflag-1}

### profanityFlag

```cpp
bool profanityFlag
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:185

---

{#characterset-2}

### characterSet

```cpp
u8 characterSet
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:186

Character set for text data.

---

{#pad-13}

### pad

```cpp
u8 pad
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:187

---

{#friendkey-2}

### friendKey

```cpp
FriendKey friendKey
```

Type: [`FriendKey`](doxy-FriendKey.md#friendkey)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:188

Friend key of this friend.

---

{#friendprofile-3}

### friendProfile

```cpp
FriendProfile friendProfile
```

Type: [`FriendProfile`](doxy-FriendProfile.md#friendprofile-1)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:189

Friend profile of this friend.

---

{#mii-4}

### mii

```cpp
FriendMii mii
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:190

Mii data of this friend.

---

{#screenname-3}

### screenName

```cpp
MiiScreenName screenName
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:191

UTF-16 screen name of this friend.

---

{#reserved-10}

### reserved

```cpp
u8 reserved[0x12A]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:192

