{#am_ticketlimitinfo}

# AM_TicketLimitInfo

```cpp
#include <am.h>
```

```cpp
struct AM_TicketLimitInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:37

Contains information about the limits section of a ticket.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`flags`](#flags-9)  | Enabled ticket limit types. [AM_TicketLimitFlag](../api.md#am_ticketlimitflag). |
| [`u8`](../api.md#u8) | [`maxPlaycount`](#maxplaycount)  | The maximum play count when the ticket has a play count limit. |
| [`u8`](../api.md#u8) | [`reserved`](#reserved-6)  |  |

---

{#flags-9}

### flags

```cpp
u8 flags
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:39

Enabled ticket limit types. [AM_TicketLimitFlag](../api.md#am_ticketlimitflag).

---

{#maxplaycount}

### maxPlaycount

```cpp
u8 maxPlaycount
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:40

The maximum play count when the ticket has a play count limit.

---

{#reserved-6}

### reserved

```cpp
u8 reserved[14]
```

Defined in C:/devkitPro/libctru/include/3ds/services/am.h:41

