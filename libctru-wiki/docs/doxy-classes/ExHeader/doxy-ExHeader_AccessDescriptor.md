{#exheader_accessdescriptor}

# ExHeader_AccessDescriptor

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_AccessDescriptor
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:187

Extended header access descriptor.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`signature`](#signature-3)  | The signature of the access descriptor (RSA-2048-SHA256). |
| [`u8`](../api.md#u8) | [`ncchModulus`](#ncchmodulus)  | The modulus used for the above signature, with 65537 as public exponent. |
| [`ExHeader_AccessControlInfo`](doxy-ExHeader_AccessControlInfo.md#exheader_accesscontrolinfo) | [`acli`](#acli)  | This is compared for equality with the first ACI by Process9, see [ExHeader_AccessControlInfo](doxy-ExHeader_AccessControlInfo.md#exheader_accesscontrolinfo). |

---

{#signature-3}

### signature

```cpp
u8 signature[0x100]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:189

The signature of the access descriptor (RSA-2048-SHA256).

---

{#ncchmodulus}

### ncchModulus

```cpp
u8 ncchModulus[0x100]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:190

The modulus used for the above signature, with 65537 as public exponent.

---

{#acli}

### acli

```cpp
ExHeader_AccessControlInfo acli
```

Type: [`ExHeader_AccessControlInfo`](doxy-ExHeader_AccessControlInfo.md#exheader_accesscontrolinfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:191

This is compared for equality with the first ACI by Process9, see [ExHeader_AccessControlInfo](doxy-ExHeader_AccessControlInfo.md#exheader_accesscontrolinfo).

