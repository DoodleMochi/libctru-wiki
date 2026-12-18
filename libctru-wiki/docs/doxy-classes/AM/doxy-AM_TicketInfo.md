{#am_ticketinfo}

# AM_TicketInfo

```cpp
#include <am.h>
```

```cpp
struct AM_TicketInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:22

Contains information about a ticket.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u64`](../api.md#u64) | [`titleId`](#titleid-2)  | Title ID of the corresponding title. |
| [`u64`](../api.md#u64) | [`ticketId`](#ticketid)  | Ticket ID. |
| [`u16`](../api.md#u16) | [`titleVersion`](#titleversion)  | Title version at the time the ticket was issued. |
| [`u32`](../api.md#u32) | [`size`](#size-6)  | Total size of the ticket. |

---

{#titleid-2}

### titleId

```cpp
u64 titleId
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:24

Title ID of the corresponding title.

---

{#ticketid}

### ticketId

```cpp
u64 ticketId
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:25

Ticket ID.

---

{#titleversion}

### titleVersion

```cpp
u16 titleVersion
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:26

Title version at the time the ticket was issued.

---

{#size-6}

### size

```cpp
u32 size
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:27

Total size of the ticket.

