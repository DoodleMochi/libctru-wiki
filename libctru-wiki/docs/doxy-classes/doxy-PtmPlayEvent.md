{#ptmplayevent}

# PtmPlayEvent

```cpp
#include <ptmplays.h>
```

```cpp
struct PtmPlayEvent
```

Defined in C:/devkitPro/libctru/include/3ds/services/ptmplays.h:33

Play event entry.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`tidHigh`](#tidhigh)  | Upper 32 bits of title ID. |
| [`u32`](api.md#u32) | [`tidLow`](#tidlow)  | Lower 32 bits of title ID. |
| [`PtmPlayEventType`](api.md#ptmplayeventtype) | [`type`](#type-5)  | Event type. |
| [`u32`](api.md#u32) | [`minutesSince2000`](#minutessince2000)  | Number of minutes elapsed since 2000-01-01 00:00. |

---

{#tidhigh}

### tidHigh

```cpp
u32 tidHigh
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmplays.h:34

Upper 32 bits of title ID.

#### Referenced by

- [`ptmplays.h::ptmGetPlayEventTitleId`](api.md#ptmgetplayeventtitleid)

---

{#tidlow}

### tidLow

```cpp
u32 tidLow
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmplays.h:35

Lower 32 bits of title ID.

#### Referenced by

- [`ptmplays.h::ptmGetPlayEventTitleId`](api.md#ptmgetplayeventtitleid)

---

{#type-5}

### type

```cpp
PtmPlayEventType type
```

Type: [`PtmPlayEventType`](api.md#ptmplayeventtype)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmplays.h:36

Event type.

---

{#minutessince2000}

### minutesSince2000

```cpp
u32 minutesSince2000
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmplays.h:37

Number of minutes elapsed since 2000-01-01 00:00.

