{#tag_ndspwavebuf}

# tag_ndspWaveBuf

```cpp
#include <ndsp.h>
```

```cpp
struct tag_ndspWaveBuf
```

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:57

Wave buffer struct.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `union tag_ndspWaveBuf::@020072312030145342371210166200235121275247106121` | [`@270020204034010133246275373222164270353027110265`](#270020204034010133246275373222164270353027110265)  |  |
| [`u32`](api.md#u32) | [`nsamples`](#nsamples)  | Total number of samples (PCM8=bytes, PCM16=halfwords, DSPADPCM=nibbles without frame headers). |
| [`ndspAdpcmData`](doxy-ndspAdpcmData.md#ndspadpcmdata) * | [`adpcm_data`](#adpcm_data)  | ADPCM data. |
| [`u32`](api.md#u32) | [`offset`](#offset-2)  | Buffer offset. Only used for capture. |
| `bool` | [`looping`](#looping)  | Whether to loop the buffer. |
| [`u8`](api.md#u8) | [`status`](#status)  | Queuing/playback status. |
| [`u16`](api.md#u16) | [`sequence_id`](#sequence_id)  | Sequence ID. Assigned automatically by ndspChnWaveBufAdd. |
| `ndspWaveBuf` * | [`next`](#next-2)  | Next buffer to play. Used internally, do not modify. |

---

{#270020204034010133246275373222164270353027110265}

### @270020204034010133246275373222164270353027110265

```cpp
union tag_ndspWaveBuf::@020072312030145342371210166200235121275247106121 @270020204034010133246275373222164270353027110265
```

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:65

---

{#nsamples}

### nsamples

```cpp
u32 nsamples
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:66

Total number of samples (PCM8=bytes, PCM16=halfwords, DSPADPCM=nibbles without frame headers).

---

{#adpcm_data}

### adpcm_data

```cpp
ndspAdpcmData * adpcm_data
```

Type: [`ndspAdpcmData`](doxy-ndspAdpcmData.md#ndspadpcmdata) *

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:67

ADPCM data.

---

{#offset-2}

### offset

```cpp
u32 offset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:69

Buffer offset. Only used for capture.

---

{#looping}

### looping

```cpp
bool looping
```

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:70

Whether to loop the buffer.

---

{#status}

### status

```cpp
u8 status
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:71

Queuing/playback status.

---

{#sequence_id}

### sequence_id

```cpp
u16 sequence_id
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:73

Sequence ID. Assigned automatically by ndspChnWaveBufAdd.

---

{#next-2}

### next

```cpp
ndspWaveBuf * next
```

Type: `ndspWaveBuf` *

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:74

Next buffer to play. Used internally, do not modify.

