{#ptmwakeevents}

# PtmWakeEvents

```cpp
#include <ptmsysm.h>
```

```cpp
struct PtmWakeEvents
```

Defined in C:/devkitPro/libctru/include/3ds/services/ptmsysm.h:10

PDN wake events and MCU interrupts to select, combined with those of other processes.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`pdn_wake_events`](#pdn_wake_events)  | Written to PDN_WAKE_EVENTS. Don't select bit26 (MCU), PTM will do it automatically. |
| [`u32`](api.md#u32) | [`mcu_interupt_mask`](#mcu_interupt_mask)  | MCU interrupts to check when a MCU wake event happens. |

---

{#pdn_wake_events}

### pdn_wake_events

```cpp
u32 pdn_wake_events
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmsysm.h:11

Written to PDN_WAKE_EVENTS. Don't select bit26 (MCU), PTM will do it automatically.

---

{#mcu_interupt_mask}

### mcu_interupt_mask

```cpp
u32 mcu_interupt_mask
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmsysm.h:12

MCU interrupts to check when a MCU wake event happens.

