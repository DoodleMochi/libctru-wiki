{#dmaconfig}

# DmaConfig

```cpp
#include <svc.h>
```

```cpp
struct DmaConfig
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:183

Configuration stucture for svcStartInterProcessDma.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s8`](api.md#s8) | [`channelId`](#channelid)  | Channel ID (Arm11: 0-7, Arm9: 0-1). Use -1 to auto-assign to a free channel (Arm11: 3-7, Arm9: 0-1). |
| [`s8`](api.md#s8) | [`endianSwapSize`](#endianswapsize)  | Endian swap size (can be 0). |
| [`u8`](api.md#u8) | [`flags`](#flags-1)  | DMACFG_* flags. |
| [`u8`](api.md#u8) | [`_padding`](#_padding)  |  |
| [`DmaDeviceConfig`](doxy-DmaDeviceConfig.md#dmadeviceconfig) | [`srcCfg`](#srccfg)  | Source device configuration, read if DMACFG_SRC_IS_DEVICE and/or DMACFG_USE_SRC_CONFIG are set. |
| [`DmaDeviceConfig`](doxy-DmaDeviceConfig.md#dmadeviceconfig) | [`dstCfg`](#dstcfg)  | Destination device configuration, read if DMACFG_SRC_IS_DEVICE and/or DMACFG_USE_SRC_CONFIG are set. |

---

{#channelid}

### channelId

```cpp
s8 channelId
```

Type: [`s8`](api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:184

Channel ID (Arm11: 0-7, Arm9: 0-1). Use -1 to auto-assign to a free channel (Arm11: 3-7, Arm9: 0-1).

#### Referenced by

- `svc.h::dmaConfigInitDefault`

---

{#endianswapsize}

### endianSwapSize

```cpp
s8 endianSwapSize
```

Type: [`s8`](api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:185

Endian swap size (can be 0).

#### Referenced by

- `svc.h::dmaConfigInitDefault`

---

{#flags-1}

### flags

```cpp
u8 flags
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:186

DMACFG_* flags.

#### Referenced by

- `svc.h::dmaConfigInitDefault`

---

{#_padding}

### _padding

```cpp
u8 _padding
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:187

---

{#srccfg}

### srcCfg

```cpp
DmaDeviceConfig srcCfg
```

Type: [`DmaDeviceConfig`](doxy-DmaDeviceConfig.md#dmadeviceconfig)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:188

Source device configuration, read if DMACFG_SRC_IS_DEVICE and/or DMACFG_USE_SRC_CONFIG are set.

#### Referenced by

- `svc.h::dmaConfigInitDefault`

---

{#dstcfg}

### dstCfg

```cpp
DmaDeviceConfig dstCfg
```

Type: [`DmaDeviceConfig`](doxy-DmaDeviceConfig.md#dmadeviceconfig)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:189

Destination device configuration, read if DMACFG_SRC_IS_DEVICE and/or DMACFG_USE_SRC_CONFIG are set.

#### Referenced by

- `svc.h::dmaConfigInitDefault`

