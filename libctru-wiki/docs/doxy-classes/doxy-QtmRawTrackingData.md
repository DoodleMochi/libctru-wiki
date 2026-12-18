{#qtmrawtrackingdata}

# QtmRawTrackingData

```cpp
#include <qtm.h>
```

```cpp
struct QtmRawTrackingData
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:144

QTM raw head tracking data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `bool` | [`headTracked`](#headtracked-1)  | Eye position detected or predicted, equals (confidenceLevel > 0). If false, QTM will attempt to make a guess based on gyro data. If the console isn't moving either, then QTM will assume the user's eyes are progressively moving back to face the screen. |
| [`u8`](api.md#u8) | [`_padding`](#_padding-3)  | Padding. |
| [`u32`](api.md#u32) | [`singletonQtmPtr`](#singletonqtmptr)  | Pointer to head-tracking singleton pointer, in QTM's .bss, located in N3DS extra memory. |
| `float` | [`confidenceLevel`](#confidencelevel-1)  | Head tracking confidence level (0 to 1). |
| `float` | [`rawEyeCameraCoordinates`](#raweyecameracoordinates)  | Raw predicted or detected eye coordinates. Each eye is represented as one point. Fractional part is *not* necessarily zero. |
| `float` | [`dPitch`](#dpitch-1)  | Difference in gyro pitch from position at console boot. |
| `float` | [`dYaw`](#dyaw-1)  | Difference in gyro yaw from position at console boot. |
| `float` | [`dRoll`](#droll-1)  | Difference in gyro roll from position at console boot. |
| [`s64`](api.md#s64) | [`samplingTick`](#samplingtick-1)  | Time point the current measurements were made. |

---

{#headtracked-1}

### headTracked

```cpp
bool headTracked
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:151

Eye position detected or predicted, equals (confidenceLevel > 0). If false, QTM will attempt to make a guess based on gyro data. If the console isn't moving either, then QTM will assume the user's eyes are progressively moving back to face the screen.

Eye position detected or predicted, equals (confidenceLevel > 0).

---

{#_padding-3}

### _padding

```cpp
u8 _padding[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:152

Padding.

---

{#singletonqtmptr}

### singletonQtmPtr

```cpp
u32 singletonQtmPtr
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:153

Pointer to head-tracking singleton pointer, in QTM's .bss, located in N3DS extra memory.

---

{#confidencelevel-1}

### confidenceLevel

```cpp
float confidenceLevel
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:154

Head tracking confidence level (0 to 1).

---

{#raweyecameracoordinates}

### rawEyeCameraCoordinates

```cpp
float rawEyeCameraCoordinates[QTM_EYE_NUM][2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:162

Raw predicted or detected eye coordinates. Each eye is represented as one point. Fractional part is *not* necessarily zero.

:::note
X coord is within 0 to 320. 

:::

:::note
Y coord is within 0 to 240. 

:::

---

{#dpitch-1}

### dPitch

```cpp
float dPitch
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:164

Difference in gyro pitch from position at console boot.

---

{#dyaw-1}

### dYaw

```cpp
float dYaw
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:165

Difference in gyro yaw from position at console boot.

---

{#droll-1}

### dRoll

```cpp
float dRoll
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:166

Difference in gyro roll from position at console boot.

---

{#samplingtick-1}

### samplingTick

```cpp
s64 samplingTick
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:168

Time point the current measurements were made.

