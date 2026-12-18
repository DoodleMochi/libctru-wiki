{#mcu_pedometerstepdata}

# MCU_PedometerStepData

```cpp
struct MCU_PedometerStepData
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:252

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| struct [`MCU_PedometerStepData::MCU_PedometerTime`](doxy-MCU_PedometerStepData-MCU_PedometerTime.md#mcu_pedometertime) | [`pedometerTime`](#pedometertime)  | RTC timestamp for the time this data was last updated. |
| [`u16`](../api.md#u16) | [`stepCounts`](#stepcounts)  | Step counts for every hour in the week, with the last element referring to the current hour. |

---

{#pedometertime}

### pedometerTime

```cpp
struct MCU_PedometerStepData::MCU_PedometerTime pedometerTime
```

Type: struct [`MCU_PedometerStepData::MCU_PedometerTime`](doxy-MCU_PedometerStepData-MCU_PedometerTime.md#mcu_pedometertime)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:262

RTC timestamp for the time this data was last updated.

---

{#stepcounts}

### stepCounts

```cpp
u16 stepCounts[7 *24]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:263

Step counts for every hour in the week, with the last element referring to the current hour.

