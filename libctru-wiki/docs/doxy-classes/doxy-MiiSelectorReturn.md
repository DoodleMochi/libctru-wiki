{#miiselectorreturn}

# MiiSelectorReturn

```cpp
#include <miiselector.h>
```

```cpp
struct MiiSelectorReturn
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:55

Structure written by AppletEd.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`no_mii_selected`](#no_mii_selected)  | 0 if a Mii was selected, 1 if the selection was canceled. |
| [`u32`](api.md#u32) | [`guest_mii_was_selected`](#guest_mii_was_selected)  | 1 if a Guest Mii was selected, 0 otherwise. |
| [`u32`](api.md#u32) | [`guest_mii_index`](#guest_mii_index)  | Index of the selected Guest Mii, 0xFFFFFFFF if no guest was selected. |
| `MiiData` | [`mii`](#mii-2)  | Data of selected Mii. |
| [`u16`](api.md#u16) | [`checksum`](#checksum)  | Checksum of the returned Mii data. Stored as a big-endian value; use [miiSelectorChecksumIsValid](api.md#miiselectorchecksumisvalid) to verify. |
| [`u16`](api.md#u16) | [`guest_mii_name`](#guest_mii_name)  | Localized name of a Guest Mii, if one was selected (UTF16-LE string). Zeroed otherwise. |

---

{#no_mii_selected}

### no_mii_selected

```cpp
u32 no_mii_selected
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:57

0 if a Mii was selected, 1 if the selection was canceled.

---

{#guest_mii_was_selected}

### guest_mii_was_selected

```cpp
u32 guest_mii_was_selected
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:59

1 if a Guest Mii was selected, 0 otherwise.

---

{#guest_mii_index}

### guest_mii_index

```cpp
u32 guest_mii_index
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:60

Index of the selected Guest Mii, 0xFFFFFFFF if no guest was selected.

---

{#mii-2}

### mii

```cpp
MiiData mii
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:62

Data of selected Mii.

---

{#checksum}

### checksum

```cpp
u16 checksum
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:64

Checksum of the returned Mii data. Stored as a big-endian value; use [miiSelectorChecksumIsValid](api.md#miiselectorchecksumisvalid) to verify.

---

{#guest_mii_name}

### guest_mii_name

```cpp
u16 guest_mii_name[MIISELECTOR_GUESTMII_NAME_LEN]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:68

Localized name of a Guest Mii, if one was selected (UTF16-LE string). Zeroed otherwise.

## Private Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`_pad0x68`](#_pad0x68)  |  |

---

{#_pad0x68}

### _pad0x68

```cpp
u16 _pad0x68
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:63

