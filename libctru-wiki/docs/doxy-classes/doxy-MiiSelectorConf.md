{#miiselectorconf}

# MiiSelectorConf

```cpp
#include <miiselector.h>
```

```cpp
struct MiiSelectorConf
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:23

Parameter structure passed to AppletEd.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`enable_cancel_button`](#enable_cancel_button)  | Enables canceling of selection if nonzero. |
| [`u8`](api.md#u8) | [`enable_selecting_guests`](#enable_selecting_guests)  | Makes Guets Miis selectable if nonzero. |
| [`u8`](api.md#u8) | [`show_on_top_screen`](#show_on_top_screen)  | Shows applet on top screen if nonzero, otherwise show it on the bottom screen. |
| [`u16`](api.md#u16) | [`title`](#title)  | UTF16-LE string displayed at the top of the applet. If set to the empty string, a default title is displayed. |
| [`u8`](api.md#u8) | [`show_guest_page`](#show_guest_page)  | If nonzero, the applet shows a page with Guest Miis on launch. |
| [`u32`](api.md#u32) | [`initial_index`](#initial_index)  | Index of the initially selected Mii. If [MiiSelectorConf::show_guest_page](#show_guest_page) is set, this is the index of a Guest Mii, otherwise that of a user Mii. |
| [`u8`](api.md#u8) | [`mii_guest_whitelist`](#mii_guest_whitelist)  | Each byte set to a nonzero value enables its corresponding Guest Mii to be enabled for selection. |
| [`u8`](api.md#u8) | [`mii_whitelist`](#mii_whitelist)  | Each byte set to a nonzero value enables its corresponding user Mii to be enabled for selection. |
| [`u32`](api.md#u32) | [`magic`](#magic-1)  | Will be set to [MIISELECTOR_MAGIC](api.md#miiselector_magic) before launching the applet. |

---

{#enable_cancel_button}

### enable_cancel_button

```cpp
u8 enable_cancel_button
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:25

Enables canceling of selection if nonzero.

---

{#enable_selecting_guests}

### enable_selecting_guests

```cpp
u8 enable_selecting_guests
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:26

Makes Guets Miis selectable if nonzero.

---

{#show_on_top_screen}

### show_on_top_screen

```cpp
u8 show_on_top_screen
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:27

Shows applet on top screen if nonzero, otherwise show it on the bottom screen.

---

{#title}

### title

```cpp
u16 title[MIISELECTOR_TITLE_LEN]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:30

UTF16-LE string displayed at the top of the applet. If set to the empty string, a default title is displayed.

---

{#show_guest_page}

### show_guest_page

```cpp
u8 show_guest_page
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:33

If nonzero, the applet shows a page with Guest Miis on launch.

---

{#initial_index}

### initial_index

```cpp
u32 initial_index
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:36

Index of the initially selected Mii. If [MiiSelectorConf::show_guest_page](#show_guest_page) is set, this is the index of a Guest Mii, otherwise that of a user Mii.

#### Referenced by

- [`miiselector.h::miiSelectorSetInitialIndex`](api.md#miiselectorsetinitialindex)

---

{#mii_guest_whitelist}

### mii_guest_whitelist

```cpp
u8 mii_guest_whitelist[MIISELECTOR_GUESTMII_SLOTS]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:40

Each byte set to a nonzero value enables its corresponding Guest Mii to be enabled for selection.

---

{#mii_whitelist}

### mii_whitelist

```cpp
u8 mii_whitelist[MIISELECTOR_USERMII_SLOTS]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:43

Each byte set to a nonzero value enables its corresponding user Mii to be enabled for selection.

---

{#magic-1}

### magic

```cpp
u32 magic
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:47

Will be set to [MIISELECTOR_MAGIC](api.md#miiselector_magic) before launching the applet.

## Private Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`_unk0x3`](#_unk0x3)  |  |
| [`u8`](api.md#u8) | [`_unk0x88`](#_unk0x88)  |  |
| [`u8`](api.md#u8) | [`_unk0x8D`](#_unk0x8d)  |  |
| [`u16`](api.md#u16) | [`_unk0xFE`](#_unk0xfe)  |  |

---

{#_unk0x3}

### _unk0x3

```cpp
u8 _unk0x3[5]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:29

---

{#_unk0x88}

### _unk0x88

```cpp
u8 _unk0x88[4]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:32

---

{#_unk0x8d}

### _unk0x8D

```cpp
u8 _unk0x8D[3]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:35

---

{#_unk0xfe}

### _unk0xFE

```cpp
u16 _unk0xFE
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/miiselector.h:46

