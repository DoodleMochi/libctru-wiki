{#ndspadpcmdata}

# ndspAdpcmData

```cpp
#include <ndsp.h>
```

```cpp
struct ndspAdpcmData
```

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:37

ADPCM data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`index`](#index-1)  | Current predictor index. |
| [`s16`](api.md#s16) | [`history0`](#history0)  | Last outputted PCM16 sample. |
| [`s16`](api.md#s16) | [`history1`](#history1)  | Second to last outputted PCM16 sample. |

---

{#index-1}

### index

```cpp
u16 index
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:39

Current predictor index.

---

{#history0}

### history0

```cpp
s16 history0
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:40

Last outputted PCM16 sample.

---

{#history1}

### history1

```cpp
s16 history1
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/ndsp/ndsp.h:41

Second to last outputted PCM16 sample.

