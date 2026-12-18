{#ptmsleepconfig}

# PtmSleepConfig

```cpp
struct PtmSleepConfig
```

Defined in C:/devkitPro/libctru/include/3ds/services/ptmsysm.h:15

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`PtmWakeEvents`](doxy-PtmWakeEvents.md#ptmwakeevents) | [`exit_sleep_events`](#exit_sleep_events)  | Wake events for which the system should fully wake up. |
| [`PtmWakeEvents`](doxy-PtmWakeEvents.md#ptmwakeevents) | [`continue_sleep_events`](#continue_sleep_events)  | Wake events for which the system should return to sleep. |

---

{#exit_sleep_events}

### exit_sleep_events

```cpp
PtmWakeEvents exit_sleep_events
```

Type: [`PtmWakeEvents`](doxy-PtmWakeEvents.md#ptmwakeevents)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmsysm.h:16

Wake events for which the system should fully wake up.

---

{#continue_sleep_events}

### continue_sleep_events

```cpp
PtmWakeEvents continue_sleep_events
```

Type: [`PtmWakeEvents`](doxy-PtmWakeEvents.md#ptmwakeevents)

Defined in C:/devkitPro/libctru/include/3ds/services/ptmsysm.h:17

Wake events for which the system should return to sleep.

