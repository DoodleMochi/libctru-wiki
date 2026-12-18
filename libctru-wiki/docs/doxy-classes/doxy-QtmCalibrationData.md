{#qtmcalibrationdata}

# QtmCalibrationData

```cpp
#include <qtm.h>
```

```cpp
struct QtmCalibrationData
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:113

QTM calibration data (fully enabled/SS3D disabled) in `cfg`. Usually all-zero on N2DSXL.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `float` | [`centerBarrierPosition`](#centerbarrierposition)  | Neutral (center) barrier position/offset (with slit width of 6 units), when the user is facing directly facing the camera, that is to say, their eye midpoint normalized X coord in the camera's plane is 0, assuming the user's head is located at the expected viewing distance and at the expected eye-to-camera angle (as per the rest of this structure). This is expressed in terms of iod/12 units modulo iod/12 (thus, range is 0 to 11 included), with IOD (interocular distance) assumed to be 62mm. |
| `float` | [`translationX`](#translationx)  | Lens X coord in inner camera space? Very low value and seems to be unused. |
| `float` | [`translationY`](#translationy)  | Lens Y coord in inner camera space? Very low value and seems to be unused. |
| `float` | [`rotationZ`](#rotationz)  | Optimal eye-to-camera angle, in radians, without accounting for lens distortion. |
| `float` | [`fovX`](#fovx)  | Camera's horizontal FoV in degrees, without accounting for lens distortion. |
| `float` | [`viewingDistance`](#viewingdistance)  | Optimal viewing distance between user and top screen, assuming iod to be 62mm. |

---

{#centerbarrierposition}

### centerBarrierPosition

```cpp
float centerBarrierPosition
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:126

Neutral (center) barrier position/offset (with slit width of 6 units), when the user is facing directly facing the camera, that is to say, their eye midpoint normalized X coord in the camera's plane is 0, assuming the user's head is located at the expected viewing distance and at the expected eye-to-camera angle (as per the rest of this structure). This is expressed in terms of iod/12 units modulo iod/12 (thus, range is 0 to 11 included), with IOD (interocular distance) assumed to be 62mm.

:::note
This field is floating-point for QTM auto-adjustment purposes, however the actual barrier position in hardware is an integer. 

:::

:::note
This is the field that System Settings lets you add -1.0 to +1.0 to. 

:::

:::note
Moreover, this field can be directly changed through [QTMS_SetCenterBarrierPosition](api.md#qtms_setcenterbarrierposition). 

:::

---

{#translationx}

### translationX

```cpp
float translationX
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:128

Lens X coord in inner camera space? Very low value and seems to be unused.

---

{#translationy}

### translationY

```cpp
float translationY
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:129

Lens Y coord in inner camera space? Very low value and seems to be unused.

---

{#rotationz}

### rotationZ

```cpp
float rotationZ
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:130

Optimal eye-to-camera angle, in radians, without accounting for lens distortion.

---

{#fovx}

### fovX

```cpp
float fovX
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:131

Camera's horizontal FoV in degrees, without accounting for lens distortion.

---

{#viewingdistance}

### viewingDistance

```cpp
float viewingDistance
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:132

Optimal viewing distance between user and top screen, assuming iod to be 62mm.

