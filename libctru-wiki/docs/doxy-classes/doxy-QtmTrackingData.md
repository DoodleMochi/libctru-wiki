{#qtmtrackingdata}

# QtmTrackingData

```cpp
#include <qtm.h>
```

```cpp
struct QtmTrackingData
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:172

QTM processed head tracking data, suitable for 3D programming.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `bool` | [`headTracked`](#headtracked)  | Eye position detected or tracked with some confidence, equals (confidenceLevel > 0). Even if false, QTM may make a guess. |
| `bool` | [`faceDetected`](#facedetected)  | Whether or not the entirety of the user's face has been detected with good confidence. |
| `bool` | [`eyesDetected`](#eyesdetected)  | Whether or not the user's eyes have actually been detected with full confidence. |
| [`u8`](api.md#u8) | [`_unused`](#_unused)  | Unused. |
| `bool` | [`clamped`](#clamped)  | Whether or not the normalized eye coordinates have been clamped after accounting for lens distortion. |
| [`u8`](api.md#u8) | [`_padding`](#_padding-1)  | Padding. |
| `float` | [`confidenceLevel`](#confidencelevel)  | Head tracking confidence level (0 to 1). |
| `float` | [`eyeCameraCoordinates`](#eyecameracoordinates)  | Normalized eye coordinates, for each eye, after accounting for lens distortion, centered around camera. X coord is in the -1 to 1 range, and Y coord range depends on inverse aspect ratio (-0.75 to 0.75 on real hardware). |
| `float` | [`eyeWorldCoordinates`](#eyeworldcoordinates)  | Normalized eye coordinates, for each eye, in world space. Corresponds to [eyeCameraCoordinates](#eyecameracoordinates) multiplied by tangent of field of view. |
| `float` | [`dPitch`](#dpitch)  | Difference in gyro pitch from position at console boot. |
| `float` | [`dYaw`](#dyaw)  | Difference in gyro yaw from position at console boot. |
| `float` | [`dRoll`](#droll)  | Difference in gyro roll from position at console boot. |
| [`s64`](api.md#s64) | [`samplingTick`](#samplingtick)  | Time point the current measurements were made. |

---

{#headtracked}

### headTracked

```cpp
bool headTracked
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:173

Eye position detected or tracked with some confidence, equals (confidenceLevel > 0). Even if false, QTM may make a guess.

---

{#facedetected}

### faceDetected

```cpp
bool faceDetected
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:174

Whether or not the entirety of the user's face has been detected with good confidence.

---

{#eyesdetected}

### eyesDetected

```cpp
bool eyesDetected
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:175

Whether or not the user's eyes have actually been detected with full confidence.

---

{#_unused}

### _unused

```cpp
u8 _unused
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:176

Unused.

---

{#clamped}

### clamped

```cpp
bool clamped
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:177

Whether or not the normalized eye coordinates have been clamped after accounting for lens distortion.

---

{#_padding-1}

### _padding

```cpp
u8 _padding[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:178

Padding.

---

{#confidencelevel}

### confidenceLevel

```cpp
float confidenceLevel
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:180

Head tracking confidence level (0 to 1).

---

{#eyecameracoordinates}

### eyeCameraCoordinates

```cpp
float eyeCameraCoordinates[QTM_EYE_NUM][2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:188

Normalized eye coordinates, for each eye, after accounting for lens distortion, centered around camera. X coord is in the -1 to 1 range, and Y coord range depends on inverse aspect ratio (-0.75 to 0.75 on real hardware).

:::note
On real hardware, X coord equals `((rawX / 160.0) - 1.00) * 1.0639` before clamping. 

:::

:::note
On real hardware, Y coord equals `((rawY / 160.0) - 0.75) * 1.0637` before clamping. 

:::

---

{#eyeworldcoordinates}

### eyeWorldCoordinates

```cpp
float eyeWorldCoordinates[QTM_EYE_NUM][2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:196

Normalized eye coordinates, for each eye, in world space. Corresponds to [eyeCameraCoordinates](#eyecameracoordinates) multiplied by tangent of field of view.

:::note
On real hardware, X coord equals `eyeCameraCoordinates.x * tan(64.9 deg / 2)`. 

:::

:::note
On real hardware, Y coord equals `eyeCameraCoordinates.x * tan(51.0 deg / 2)`. 

:::

---

{#dpitch}

### dPitch

```cpp
float dPitch
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:198

Difference in gyro pitch from position at console boot.

---

{#dyaw}

### dYaw

```cpp
float dYaw
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:199

Difference in gyro yaw from position at console boot.

---

{#droll}

### dRoll

```cpp
float dRoll
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:200

Difference in gyro roll from position at console boot.

---

{#samplingtick}

### samplingTick

```cpp
s64 samplingTick
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:203

Time point the current measurements were made.

