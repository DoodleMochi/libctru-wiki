{#cflstoredata}

# CFLStoreData

```cpp
#include <mii.h>
```

```cpp
struct CFLStoreData
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:175

Mii [CFLStoreData](#cflstoredata) (CTR Face Library Store Data) structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `MiiData` | [`miiData`](#miidata)  | Common shared Mii data structure. |
| [`u8`](api.md#u8) | [`pad`](#pad-7)  | Padding (usually left as zeros). |
| [`u16`](api.md#u16) | [`crc16`](#crc16)  | CRC16 over the previous 0x5E of data. |

---

{#miidata}

### miiData

```cpp
MiiData miiData
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:177

Common shared Mii data structure.

---

{#pad-7}

### pad

```cpp
u8 pad[2]
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:178

Padding (usually left as zeros).

---

{#crc16}

### crc16

```cpp
u16 crc16
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:179

CRC16 over the previous 0x5E of data.

