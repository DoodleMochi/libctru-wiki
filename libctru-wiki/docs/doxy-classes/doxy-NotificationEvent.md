{#notificationevent}

# NotificationEvent

```cpp
#include <frd.h>
```

```cpp
struct NotificationEvent
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:119

Friend Notification Event structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`type`](#type-9)  | Type of event. |
| [`u8`](api.md#u8) | [`padding`](#padding-7)  |  |
| [`FriendKey`](doxy-FriendKey.md#friendkey) | [`sender`](#sender)  | Friend key of friend who caused this notification event to be sent. |

---

{#type-9}

### type

```cpp
u8 type
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:121

Type of event.

---

{#padding-7}

### padding

```cpp
u8 padding[7]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:122

---

{#sender}

### sender

```cpp
FriendKey sender
```

Type: [`FriendKey`](doxy-FriendKey.md#friendkey)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:123

Friend key of friend who caused this notification event to be sent.

