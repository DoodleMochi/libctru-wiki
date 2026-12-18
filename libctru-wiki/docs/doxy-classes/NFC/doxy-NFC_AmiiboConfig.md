{#nfc_amiiboconfig}

# NFC_AmiiboConfig

```cpp
#include <nfc.h>
```

```cpp
struct NFC_AmiiboConfig
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:70

AmiiboConfig structure, see also here: [https://3dbrew.org/wiki/NFC:GetAmiiboConfig](https://3dbrew.org/wiki/NFC:GetAmiiboConfig).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](../api.md#u16) | [`lastwritedate_year`](#lastwritedate_year)  |  |
| [`u8`](../api.md#u8) | [`lastwritedate_month`](#lastwritedate_month)  |  |
| [`u8`](../api.md#u8) | [`lastwritedate_day`](#lastwritedate_day)  |  |
| [`u16`](../api.md#u16) | [`write_counter`](#write_counter)  |  |
| [`u8`](../api.md#u8) | [`characterID`](#characterid)  |  |
| [`u8`](../api.md#u8) | [`series`](#series)  | the first element is the collection ID, the second the character in this collection, the third the variant |
| [`u16`](../api.md#u16) | [`amiiboID`](#amiiboid)  | ID of the series. |
| [`u8`](../api.md#u8) | [`type`](#type-11)  | ID shared by all exact same amiibo. Some amiibo are only distinguished by this one like regular SMB Series Mario and the gold one. |
| [`u8`](../api.md#u8) | [`pagex4_byte3`](#pagex4_byte3)  | Type of amiibo 0 = figure, 1 = card, 2 = plush. |
| [`u16`](../api.md#u16) | [`appdata_size`](#appdata_size-1)  |  |
| [`u8`](../api.md#u8) | [`zeros`](#zeros)  | "NFC module writes hard-coded u8 value 0xD8 here. This is the size of the Amiibo AppData, apps can use this with the AppData R/W commands. ..." |

---

{#lastwritedate_year}

### lastwritedate_year

```cpp
u16 lastwritedate_year
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:71

---

{#lastwritedate_month}

### lastwritedate_month

```cpp
u8 lastwritedate_month
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:72

---

{#lastwritedate_day}

### lastwritedate_day

```cpp
u8 lastwritedate_day
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:73

---

{#write_counter}

### write_counter

```cpp
u16 write_counter
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:74

---

{#characterid}

### characterID

```cpp
u8 characterID[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:75

---

{#series}

### series

```cpp
u8 series
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:76

the first element is the collection ID, the second the character in this collection, the third the variant

---

{#amiiboid}

### amiiboID

```cpp
u16 amiiboID
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:77

ID of the series.

---

{#type-11}

### type

```cpp
u8 type
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:78

ID shared by all exact same amiibo. Some amiibo are only distinguished by this one like regular SMB Series Mario and the gold one.

---

{#pagex4_byte3}

### pagex4_byte3

```cpp
u8 pagex4_byte3
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:79

Type of amiibo 0 = figure, 1 = card, 2 = plush.

---

{#appdata_size-1}

### appdata_size

```cpp
u16 appdata_size
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:80

---

{#zeros}

### zeros

```cpp
u8 zeros[0x30]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:81

"NFC module writes hard-coded u8 value 0xD8 here. This is the size of the Amiibo AppData, apps can use this with the AppData R/W commands. ..."

