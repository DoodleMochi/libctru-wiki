{#dmadeviceconfig}

# DmaDeviceConfig

```cpp
#include <svc.h>
```

```cpp
struct DmaDeviceConfig
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:173

Device configuration structure, part of [DmaConfig](doxy-DmaConfig.md#dmaconfig).

:::note

* if (and only if) src/dst is a device, then src/dst won't be auto-incremented.
* the kernel uses DMAMOV instead of DMAADNH, when having to decrement (possibly working around an erratum); this forces all loops to be unrolled &ndash; you need to keep that in mind when using negative increments, as the kernel uses a limit of 100 DMA instruction bytes per channel. 

:::

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s8`](api.md#s8) | [`deviceId`](#deviceid-1)  | DMA device ID. |
| [`s8`](api.md#s8) | [`allowedAlignments`](#allowedalignments)  | Mask of allowed access alignments (8, 4, 2, 1). |
| [`s16`](api.md#s16) | [`burstSize`](#burstsize)  | Number of bytes transferred in a burst loop. Can be 0 (in which case the max allowed alignment is used as unit). |
| [`s16`](api.md#s16) | [`transferSize`](#transfersize)  | Number of bytes transferred in a "transfer" loop (made of burst loops). |
| [`s16`](api.md#s16) | [`burstStride`](#burststride)  | Burst loop stride, can be <= 0. |
| [`s16`](api.md#s16) | [`transferStride`](#transferstride)  | "Transfer" loop stride, can be <= 0. |

---

{#deviceid-1}

### deviceId

```cpp
s8 deviceId
```

Type: [`s8`](api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:174

DMA device ID.

#### Referenced by

- `svc.h::dmaDeviceConfigInitDefault`

---

{#allowedalignments}

### allowedAlignments

```cpp
s8 allowedAlignments
```

Type: [`s8`](api.md#s8)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:175

Mask of allowed access alignments (8, 4, 2, 1).

#### Referenced by

- `svc.h::dmaDeviceConfigInitDefault`

---

{#burstsize}

### burstSize

```cpp
s16 burstSize
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:176

Number of bytes transferred in a burst loop. Can be 0 (in which case the max allowed alignment is used as unit).

#### Referenced by

- `svc.h::dmaDeviceConfigInitDefault`

---

{#transfersize}

### transferSize

```cpp
s16 transferSize
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:177

Number of bytes transferred in a "transfer" loop (made of burst loops).

#### Referenced by

- `svc.h::dmaDeviceConfigInitDefault`

---

{#burststride}

### burstStride

```cpp
s16 burstStride
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:178

Burst loop stride, can be <= 0.

#### Referenced by

- `svc.h::dmaDeviceConfigInitDefault`

---

{#transferstride}

### transferStride

```cpp
s16 transferStride
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:179

"Transfer" loop stride, can be <= 0.

#### Referenced by

- `svc.h::dmaDeviceConfigInitDefault`

