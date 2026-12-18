{#eulaentry}

# EulaEntry

```cpp
#include <act.h>
```

```cpp
struct EulaEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:216

EULA entry header structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`countryCode`](#countrycode-1)  | ISO 3166-1 A-2 country code. |
| [`u8`](api.md#u8) | [`pad`](#pad)  |  |
| `char` | [`languageCode`](#languagecode-1)  | ISO 639 Set 1 language code. |
| [`u8`](api.md#u8) | [`pad2`](#pad2)  |  |
| [`u16`](api.md#u16) | [`eulaVersion`](#eulaversion-2)  |  |
| [`u8`](api.md#u8) | [`pad3`](#pad3)  |  |
| [`u32`](api.md#u32) | [`nextEntryOffset`](#nextentryoffset)  | Offset of next EULA entry, relative to full data blob. |
| [`u32`](api.md#u32) | [`eulaTypeOffset`](#eulatypeoffset)  | Offset of the EulaType within textData. |
| [`u32`](api.md#u32) | [`agreeTextOffset`](#agreetextoffset)  | Offset of the AgreeText within textData. |
| [`u32`](api.md#u32) | [`nonAgreeTextOffset`](#nonagreetextoffset)  | Offset of the NonAgreeText within textData. |
| [`u32`](api.md#u32) | [`languageNameOffset`](#languagenameoffset)  | Offset of the LanguageName within textData. |
| [`u32`](api.md#u32) | [`mainTitleOffset`](#maintitleoffset)  | Offset of the MainTitle within textData. |
| [`u32`](api.md#u32) | [`mainTextOffset`](#maintextoffset)  | Offset of the MainText within textData. |
| [`u32`](api.md#u32) | [`subTitleOffset`](#subtitleoffset)  | Offset of the SubTitle within textData. |
| [`u32`](api.md#u32) | [`subTextOffset`](#subtextoffset)  | Offset of the SubText within textData. |
| `char` | [`textData`](#textdata)  |  |

---

{#countrycode-1}

### countryCode

```cpp
char countryCode[2+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:218

ISO 3166-1 A-2 country code.

---

{#pad}

### pad

```cpp
u8 pad
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:219

---

{#languagecode-1}

### languageCode

```cpp
char languageCode[2+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:220

ISO 639 Set 1 language code.

---

{#pad2}

### pad2

```cpp
u8 pad2
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:221

---

{#eulaversion-2}

### eulaVersion

```cpp
u16 eulaVersion
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:222

---

{#pad3}

### pad3

```cpp
u8 pad3[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:223

---

{#nextentryoffset}

### nextEntryOffset

```cpp
u32 nextEntryOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:224

Offset of next EULA entry, relative to full data blob.

---

{#eulatypeoffset}

### eulaTypeOffset

```cpp
u32 eulaTypeOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:225

Offset of the EulaType within textData.

---

{#agreetextoffset}

### agreeTextOffset

```cpp
u32 agreeTextOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:226

Offset of the AgreeText within textData.

---

{#nonagreetextoffset}

### nonAgreeTextOffset

```cpp
u32 nonAgreeTextOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:227

Offset of the NonAgreeText within textData.

---

{#languagenameoffset}

### languageNameOffset

```cpp
u32 languageNameOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:228

Offset of the LanguageName within textData.

---

{#maintitleoffset}

### mainTitleOffset

```cpp
u32 mainTitleOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:229

Offset of the MainTitle within textData.

---

{#maintextoffset}

### mainTextOffset

```cpp
u32 mainTextOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:230

Offset of the MainText within textData.

---

{#subtitleoffset}

### subTitleOffset

```cpp
u32 subTitleOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:231

Offset of the SubTitle within textData.

---

{#subtextoffset}

### subTextOffset

```cpp
u32 subTextOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:232

Offset of the SubText within textData.

---

{#textdata}

### textData

```cpp
char textData[]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:233

