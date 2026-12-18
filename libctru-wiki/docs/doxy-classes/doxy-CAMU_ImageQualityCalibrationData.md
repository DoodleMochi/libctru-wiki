{#camu_imagequalitycalibrationdata}

# CAMU_ImageQualityCalibrationData

```cpp
#include <cam.h>
```

```cpp
struct CAMU_ImageQualityCalibrationData
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:168

Image quality calibration data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s16`](api.md#s16) | [`aeBaseTarget`](#aebasetarget)  | Auto exposure base target brightness. |
| [`s16`](api.md#s16) | [`kRL`](#krl)  | Left color correction matrix red normalization coefficient. |
| [`s16`](api.md#s16) | [`kGL`](#kgl)  | Left color correction matrix green normalization coefficient. |
| [`s16`](api.md#s16) | [`kBL`](#kbl)  | Left color correction matrix blue normalization coefficient. |
| [`s16`](api.md#s16) | [`ccmPosition`](#ccmposition)  | Color correction matrix position. |
| [`u16`](api.md#u16) | [`awbCcmL9Right`](#awbccml9right)  | Right camera, left color correction matrix red/green gain. |
| [`u16`](api.md#u16) | [`awbCcmL9Left`](#awbccml9left)  | Left camera, left color correction matrix red/green gain. |
| [`u16`](api.md#u16) | [`awbCcmL10Right`](#awbccml10right)  | Right camera, left color correction matrix blue/green gain. |
| [`u16`](api.md#u16) | [`awbCcmL10Left`](#awbccml10left)  | Left camera, left color correction matrix blue/green gain. |
| [`u16`](api.md#u16) | [`awbX0Right`](#awbx0right)  | Right camera, color correction matrix position threshold. |
| [`u16`](api.md#u16) | [`awbX0Left`](#awbx0left)  | Left camera, color correction matrix position threshold. |

---

{#aebasetarget}

### aeBaseTarget

```cpp
s16 aeBaseTarget
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:169

Auto exposure base target brightness.

---

{#krl}

### kRL

```cpp
s16 kRL
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:170

Left color correction matrix red normalization coefficient.

---

{#kgl}

### kGL

```cpp
s16 kGL
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:171

Left color correction matrix green normalization coefficient.

---

{#kbl}

### kBL

```cpp
s16 kBL
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:172

Left color correction matrix blue normalization coefficient.

---

{#ccmposition}

### ccmPosition

```cpp
s16 ccmPosition
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:173

Color correction matrix position.

---

{#awbccml9right}

### awbCcmL9Right

```cpp
u16 awbCcmL9Right
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:174

Right camera, left color correction matrix red/green gain.

---

{#awbccml9left}

### awbCcmL9Left

```cpp
u16 awbCcmL9Left
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:175

Left camera, left color correction matrix red/green gain.

---

{#awbccml10right}

### awbCcmL10Right

```cpp
u16 awbCcmL10Right
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:176

Right camera, left color correction matrix blue/green gain.

---

{#awbccml10left}

### awbCcmL10Left

```cpp
u16 awbCcmL10Left
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:177

Left camera, left color correction matrix blue/green gain.

---

{#awbx0right}

### awbX0Right

```cpp
u16 awbX0Right
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:178

Right camera, color correction matrix position threshold.

---

{#awbx0left}

### awbX0Left

```cpp
u16 awbX0Left
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:179

Left camera, color correction matrix position threshold.

