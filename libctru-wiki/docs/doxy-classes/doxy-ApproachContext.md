{#approachcontext}

# ApproachContext

```cpp
#include <frd.h>
```

```cpp
struct ApproachContext
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:151

Encrypted inner Approach Context structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`FriendProfile`](doxy-FriendProfile.md#friendprofile-1) | [`friendProfile`](#friendprofile-2)  |  |
| `bool` | [`hasMii`](#hasmii)  |  |
| `bool` | [`profanityFlag`](#profanityflag)  |  |
| [`u8`](api.md#u8) | [`characterSet`](#characterset-1)  |  |
| [`u8`](api.md#u8) | [`wrappedMii`](#wrappedmii)  |  |
| `MiiScreenName` | [`screenName`](#screenname-2)  |  |
| [`u8`](api.md#u8) | [`reserved`](#reserved-4)  |  |

---

{#friendprofile-2}

### friendProfile

```cpp
FriendProfile friendProfile
```

Type: [`FriendProfile`](doxy-FriendProfile.md#friendprofile-1)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:153

---

{#hasmii}

### hasMii

```cpp
bool hasMii
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:154

---

{#profanityflag}

### profanityFlag

```cpp
bool profanityFlag
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:155

---

{#characterset-1}

### characterSet

```cpp
u8 characterSet
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:156

---

{#wrappedmii}

### wrappedMii

```cpp
u8 wrappedMii[0x70]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:157

---

{#screenname-2}

### screenName

```cpp
MiiScreenName screenName
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:158

---

{#reserved-4}

### reserved

```cpp
u8 reserved[0x10F]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:159

