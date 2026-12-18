{#fs_productinfo}

# FS_ProductInfo

```cpp
#include <fs.h>
```

```cpp
struct FS_ProductInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:190

Product information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`productCode`](#productcode)  | Product code. |
| `char` | [`companyCode`](#companycode)  | Company code. |
| [`u16`](../api.md#u16) | [`remasterVersion`](#remasterversion)  | Remaster version. |

---

{#productcode}

### productCode

```cpp
char productCode[0x10]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:192

Product code.

---

{#companycode}

### companyCode

```cpp
char companyCode[0x2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:193

Company code.

---

{#remasterversion}

### remasterVersion

```cpp
u16 remasterVersion
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:194

Remaster version.

