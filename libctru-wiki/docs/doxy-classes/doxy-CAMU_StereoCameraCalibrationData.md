{#camu_stereocameracalibrationdata}

# CAMU_StereoCameraCalibrationData

```cpp
#include <cam.h>
```

```cpp
struct CAMU_StereoCameraCalibrationData
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:183

Stereo camera calibration data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`isValidRotationXY`](#isvalidrotationxy)  | #bool Whether the X and Y rotation data is valid. |
| [`u8`](api.md#u8) | [`padding`](#padding-12)  | Padding. (Aligns isValidRotationXY to 4 bytes). |
| `float` | [`scale`](#scale-9)  | Scale to match the left camera image with the right. |
| `float` | [`rotationZ`](#rotationz-1)  | Z axis rotation to match the left camera image with the right. |
| `float` | [`translationX`](#translationx-1)  | X axis translation to match the left camera image with the right. |
| `float` | [`translationY`](#translationy-1)  | Y axis translation to match the left camera image with the right. |
| `float` | [`rotationX`](#rotationx)  | X axis rotation to match the left camera image with the right. |
| `float` | [`rotationY`](#rotationy)  | Y axis rotation to match the left camera image with the right. |
| `float` | [`angleOfViewRight`](#angleofviewright)  | Right camera angle of view. |
| `float` | [`angleOfViewLeft`](#angleofviewleft)  | Left camera angle of view. |
| `float` | [`distanceToChart`](#distancetochart)  | Distance between cameras and measurement chart. |
| `float` | [`distanceCameras`](#distancecameras)  | Distance between left and right cameras. |
| [`s16`](api.md#s16) | [`imageWidth`](#imagewidth)  | Image width. |
| [`s16`](api.md#s16) | [`imageHeight`](#imageheight)  | Image height. |
| [`u8`](api.md#u8) | [`reserved`](#reserved-16)  | Reserved for future use. (unused). |

---

{#isvalidrotationxy}

### isValidRotationXY

```cpp
u8 isValidRotationXY
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:184

#bool Whether the X and Y rotation data is valid.

---

{#padding-12}

### padding

```cpp
u8 padding[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:185

Padding. (Aligns isValidRotationXY to 4 bytes).

---

{#scale-9}

### scale

```cpp
float scale
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:186

Scale to match the left camera image with the right.

---

{#rotationz-1}

### rotationZ

```cpp
float rotationZ
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:187

Z axis rotation to match the left camera image with the right.

---

{#translationx-1}

### translationX

```cpp
float translationX
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:188

X axis translation to match the left camera image with the right.

---

{#translationy-1}

### translationY

```cpp
float translationY
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:189

Y axis translation to match the left camera image with the right.

---

{#rotationx}

### rotationX

```cpp
float rotationX
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:190

X axis rotation to match the left camera image with the right.

---

{#rotationy}

### rotationY

```cpp
float rotationY
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:191

Y axis rotation to match the left camera image with the right.

---

{#angleofviewright}

### angleOfViewRight

```cpp
float angleOfViewRight
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:192

Right camera angle of view.

---

{#angleofviewleft}

### angleOfViewLeft

```cpp
float angleOfViewLeft
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:193

Left camera angle of view.

---

{#distancetochart}

### distanceToChart

```cpp
float distanceToChart
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:194

Distance between cameras and measurement chart.

---

{#distancecameras}

### distanceCameras

```cpp
float distanceCameras
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:195

Distance between left and right cameras.

---

{#imagewidth}

### imageWidth

```cpp
s16 imageWidth
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:196

Image width.

---

{#imageheight}

### imageHeight

```cpp
s16 imageHeight
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:197

Image height.

---

{#reserved-16}

### reserved

```cpp
u8 reserved[16]
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:198

Reserved for future use. (unused).

