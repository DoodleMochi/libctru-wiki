{#nfc_amiibosettings}

# NFC_AmiiboSettings

```cpp
#include <nfc.h>
```

```cpp
struct NFC_AmiiboSettings
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:58

AmiiboSettings structure, see also here: [https://3dbrew.org/wiki/NFC:GetAmiiboSettings](https://3dbrew.org/wiki/NFC:GetAmiiboSettings).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`mii`](#mii-3)  |  |
| [`u16`](../api.md#u16) | [`nickname`](#nickname)  | "Owner Mii." |
| [`u8`](../api.md#u8) | [`flags`](#flags-10)  | "UTF-16BE Amiibo nickname." |
| [`u8`](../api.md#u8) | [`countrycodeid`](#countrycodeid)  | "This is plaintext_amiibosettingsdata[0] & 0xF." See also the NFC_amiiboFlag enums. |
| [`u16`](../api.md#u16) | [`setupdate_year`](#setupdate_year)  | "This is plaintext_amiibosettingsdata[1]." "Country Code ID, from the system which setup this amiibo." |
| [`u8`](../api.md#u8) | [`setupdate_month`](#setupdate_month)  |  |
| [`u8`](../api.md#u8) | [`setupdate_day`](#setupdate_day)  |  |
| [`u8`](../api.md#u8) | [`unk_x7c`](#unk_x7c)  |  |

---

{#mii-3}

### mii

```cpp
u8 mii[0x60]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:59

---

{#nickname}

### nickname

```cpp
u16 nickname[11]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:60

"Owner Mii."

---

{#flags-10}

### flags

```cpp
u8 flags
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:61

"UTF-16BE Amiibo nickname."

---

{#countrycodeid}

### countrycodeid

```cpp
u8 countrycodeid
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:62

"This is plaintext_amiibosettingsdata[0] & 0xF." See also the NFC_amiiboFlag enums.

---

{#setupdate_year}

### setupdate_year

```cpp
u16 setupdate_year
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:63

"This is plaintext_amiibosettingsdata[1]." "Country Code ID, from the system which setup this amiibo."

---

{#setupdate_month}

### setupdate_month

```cpp
u8 setupdate_month
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:64

---

{#setupdate_day}

### setupdate_day

```cpp
u8 setupdate_day
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:65

---

{#unk_x7c}

### unk_x7c

```cpp
u8 unk_x7c[0x2c]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:66

