{#nfc_appdatainitstruct}

# NFC_AppDataInitStruct

```cpp
#include <nfc.h>
```

```cpp
struct NFC_AppDataInitStruct
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:85

Used by [nfcInitializeWriteAppData()](../api.md#nfcinitializewriteappdata) internally, see also here: [https://3dbrew.org/wiki/NFC:GetAppDataInitStruct](https://3dbrew.org/wiki/NFC:GetAppDataInitStruct).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`data_x0`](#data_x0)  |  |
| [`u8`](../api.md#u8) | [`data_xc`](#data_xc)  |  |

---

{#data_x0}

### data_x0

```cpp
u8 data_x0[0xC]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:86

---

{#data_xc}

### data_xc

```cpp
u8 data_xc[0x30]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:87

