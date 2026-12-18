{#camu_packageparametercameraselect}

# CAMU_PackageParameterCameraSelect

```cpp
#include <cam.h>
```

```cpp
struct CAMU_PackageParameterCameraSelect
```

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:202

Batch camera configuration for use without a context.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`camera`](#camera-1)  | Selected camera. |
| [`s8`](api.md#s8) | [`exposure`](#exposure)  | Camera exposure. |
| [`u8`](api.md#u8) | [`whiteBalance`](#whitebalance)  | [CAMU_WhiteBalance](api.md#camu_whitebalance) Camera white balance. |
| [`s8`](api.md#s8) | [`sharpness`](#sharpness)  | Camera sharpness. |
| [`u8`](api.md#u8) | [`autoExposureOn`](#autoexposureon)  | #bool Whether to automatically determine the proper exposure. |
| [`u8`](api.md#u8) | [`autoWhiteBalanceOn`](#autowhitebalanceon)  | #bool Whether to automatically determine the white balance mode. |
| [`u8`](api.md#u8) | [`frameRate`](#framerate)  | [CAMU_FrameRate](api.md#camu_framerate) Camera frame rate. |
| [`u8`](api.md#u8) | [`photoMode`](#photomode)  | [CAMU_PhotoMode](api.md#camu_photomode) Camera photo mode. |
| [`u8`](api.md#u8) | [`contrast`](#contrast)  | [CAMU_Contrast](api.md#camu_contrast) Camera contrast. |
| [`u8`](api.md#u8) | [`lensCorrection`](#lenscorrection)  | [CAMU_LensCorrection](api.md#camu_lenscorrection) Camera lens correction. |
| [`u8`](api.md#u8) | [`noiseFilterOn`](#noisefilteron)  | #bool Whether to enable the camera's noise filter. |
| [`u8`](api.md#u8) | [`padding`](#padding-13)  | Padding. (Aligns last 3 fields to 4 bytes). |
| [`s16`](api.md#s16) | [`autoExposureWindowX`](#autoexposurewindowx)  | X of the region to use for auto exposure. |
| [`s16`](api.md#s16) | [`autoExposureWindowY`](#autoexposurewindowy)  | Y of the region to use for auto exposure. |
| [`s16`](api.md#s16) | [`autoExposureWindowWidth`](#autoexposurewindowwidth)  | Width of the region to use for auto exposure. |
| [`s16`](api.md#s16) | [`autoExposureWindowHeight`](#autoexposurewindowheight)  | Height of the region to use for auto exposure. |
| [`s16`](api.md#s16) | [`autoWhiteBalanceWindowX`](#autowhitebalancewindowx)  | X of the region to use for auto white balance. |
| [`s16`](api.md#s16) | [`autoWhiteBalanceWindowY`](#autowhitebalancewindowy)  | Y of the region to use for auto white balance. |
| [`s16`](api.md#s16) | [`autoWhiteBalanceWindowWidth`](#autowhitebalancewindowwidth)  | Width of the region to use for auto white balance. |
| [`s16`](api.md#s16) | [`autoWhiteBalanceWindowHeight`](#autowhitebalancewindowheight)  | Height of the region to use for auto white balance. |

---

{#camera-1}

### camera

```cpp
u8 camera
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:203

Selected camera.

---

{#exposure}

### exposure

```cpp
s8 exposure
```

Type: [`s8`](api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:204

Camera exposure.

---

{#whitebalance}

### whiteBalance

```cpp
u8 whiteBalance
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:205

[CAMU_WhiteBalance](api.md#camu_whitebalance) Camera white balance.

---

{#sharpness}

### sharpness

```cpp
s8 sharpness
```

Type: [`s8`](api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:206

Camera sharpness.

---

{#autoexposureon}

### autoExposureOn

```cpp
u8 autoExposureOn
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:207

#bool Whether to automatically determine the proper exposure.

---

{#autowhitebalanceon}

### autoWhiteBalanceOn

```cpp
u8 autoWhiteBalanceOn
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:208

#bool Whether to automatically determine the white balance mode.

---

{#framerate}

### frameRate

```cpp
u8 frameRate
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:209

[CAMU_FrameRate](api.md#camu_framerate) Camera frame rate.

---

{#photomode}

### photoMode

```cpp
u8 photoMode
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:210

[CAMU_PhotoMode](api.md#camu_photomode) Camera photo mode.

---

{#contrast}

### contrast

```cpp
u8 contrast
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:211

[CAMU_Contrast](api.md#camu_contrast) Camera contrast.

---

{#lenscorrection}

### lensCorrection

```cpp
u8 lensCorrection
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:212

[CAMU_LensCorrection](api.md#camu_lenscorrection) Camera lens correction.

---

{#noisefilteron}

### noiseFilterOn

```cpp
u8 noiseFilterOn
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:213

#bool Whether to enable the camera's noise filter.

---

{#padding-13}

### padding

```cpp
u8 padding
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:214

Padding. (Aligns last 3 fields to 4 bytes).

---

{#autoexposurewindowx}

### autoExposureWindowX

```cpp
s16 autoExposureWindowX
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:215

X of the region to use for auto exposure.

---

{#autoexposurewindowy}

### autoExposureWindowY

```cpp
s16 autoExposureWindowY
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:216

Y of the region to use for auto exposure.

---

{#autoexposurewindowwidth}

### autoExposureWindowWidth

```cpp
s16 autoExposureWindowWidth
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:217

Width of the region to use for auto exposure.

---

{#autoexposurewindowheight}

### autoExposureWindowHeight

```cpp
s16 autoExposureWindowHeight
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:218

Height of the region to use for auto exposure.

---

{#autowhitebalancewindowx}

### autoWhiteBalanceWindowX

```cpp
s16 autoWhiteBalanceWindowX
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:219

X of the region to use for auto white balance.

---

{#autowhitebalancewindowy}

### autoWhiteBalanceWindowY

```cpp
s16 autoWhiteBalanceWindowY
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:220

Y of the region to use for auto white balance.

---

{#autowhitebalancewindowwidth}

### autoWhiteBalanceWindowWidth

```cpp
s16 autoWhiteBalanceWindowWidth
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:221

Width of the region to use for auto white balance.

---

{#autowhitebalancewindowheight}

### autoWhiteBalanceWindowHeight

```cpp
s16 autoWhiteBalanceWindowHeight
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/cam.h:222

Height of the region to use for auto white balance.

