{#mcu_infoledanimation}

# MCU_InfoLedAnimation

```cpp
struct MCU_InfoLedAnimation
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:197

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`ticksPerFrame`](#ticksperframe)  | The amount of time (in ticks), for which a given frame is active. Must be nonzero. (See mcuTicksFromMs). |
| [`u8`](../api.md#u8) | [`frameTransitionDelay`](#frametransitiondelay)  | Amount of time (in ticks) between pattern frames. (See mcuTicksFromMs) Set to 0 to disable interpolation, or equal to ticksPerFrame for linear interpolation. |
| [`u8`](../api.md#u8) | [`numLastFrameRepeats`](#numlastframerepeats)  | The amount of times for which the last frame should be repeated. Treated as if the pattern contains numLastFrameRepeats more of the last frame than it actually does. Set to 0xFF to repeat forever. |
| [`u8`](../api.md#u8) | [`_pad`](#_pad-10)  |  |

---

{#ticksperframe}

### ticksPerFrame

```cpp
u8 ticksPerFrame
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:199

The amount of time (in ticks), for which a given frame is active. Must be nonzero. (See mcuTicksFromMs).

---

{#frametransitiondelay}

### frameTransitionDelay

```cpp
u8 frameTransitionDelay
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:200

Amount of time (in ticks) between pattern frames. (See mcuTicksFromMs) Set to 0 to disable interpolation, or equal to ticksPerFrame for linear interpolation.

---

{#numlastframerepeats}

### numLastFrameRepeats

```cpp
u8 numLastFrameRepeats
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:201

The amount of times for which the last frame should be repeated. Treated as if the pattern contains numLastFrameRepeats more of the last frame than it actually does. Set to 0xFF to repeat forever.

---

{#_pad-10}

### _pad

```cpp
u8 _pad
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:202

