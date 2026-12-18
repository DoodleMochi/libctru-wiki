{#friendpresence}

# FriendPresence

```cpp
#include <frd.h>
```

```cpp
struct FriendPresence
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:86

Friend presence data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`Presence`](doxy-Presence.md#presence) | [`presence`](#presence-2)  | The actual presence data. |
| `bool` | [`isPresenceLoaded`](#ispresenceloaded)  | Whether or not the presence data for this user has been loaded from the server. |
| `bool` | [`hasSentInvitation`](#hassentinvitation)  | Whether or not this friend has sent the current user an invitation. |
| `bool` | [`found`](#found)  | Whether or not this friend was found. |
| [`u8`](api.md#u8) | [`pad`](#pad-4)  |  |

---

{#presence-2}

### presence

```cpp
Presence presence
```

Type: [`Presence`](doxy-Presence.md#presence)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:88

The actual presence data.

---

{#ispresenceloaded}

### isPresenceLoaded

```cpp
bool isPresenceLoaded
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:89

Whether or not the presence data for this user has been loaded from the server.

---

{#hassentinvitation}

### hasSentInvitation

```cpp
bool hasSentInvitation
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:90

Whether or not this friend has sent the current user an invitation.

---

{#found}

### found

```cpp
bool found
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:91

Whether or not this friend was found.

---

{#pad-4}

### pad

```cpp
u8 pad
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:92

