{#nfc_appdatawritestruct}

# NFC_AppDataWriteStruct

```cpp
#include <nfc.h>
```

```cpp
struct NFC_AppDataWriteStruct
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:91

Used by [nfcWriteAppData()](../api.md#nfcwriteappdata) internally, see also: [https://3dbrew.org/wiki/NFC:WriteAppData](https://3dbrew.org/wiki/NFC:WriteAppData).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`id`](#id-4)  |  |
| [`u8`](../api.md#u8) | [`id_size`](#id_size)  |  |
| [`u8`](../api.md#u8) | [`unused_xb`](#unused_xb)  |  |

---

{#id-4}

### id

```cpp
u8 id[10]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:92

---

{#id_size}

### id_size

```cpp
u8 id_size
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:93

---

{#unused_xb}

### unused_xb

```cpp
u8 unused_xb[0x15]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:94

