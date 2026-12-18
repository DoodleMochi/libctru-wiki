{#eulainfo}

# EulaInfo

```cpp
#include <act.h>
```

```cpp
struct EulaInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:194

EULA Info structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`countryCode`](#countrycode)  | ISO 3166-1 A-2 country code. |
| `char` | [`languageCode`](#languagecode)  | ISO 639 Set 1 language code. |
| [`u16`](api.md#u16) | [`eulaVersion`](#eulaversion-1)  |  |

---

{#countrycode}

### countryCode

```cpp
char countryCode[2+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:196

ISO 3166-1 A-2 country code.

---

{#languagecode}

### languageCode

```cpp
char languageCode[2+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:197

ISO 639 Set 1 language code.

---

{#eulaversion-1}

### eulaVersion

```cpp
u16 eulaVersion
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:198

