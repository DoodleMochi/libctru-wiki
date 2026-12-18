{#mcu_storagearea}

# MCU_StorageArea

```cpp
struct MCU_StorageArea
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:306

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`firm_flags`](#firm_flags)  | See [MCU_FirmFlags](../api.md#mcu_firmflags). |
| [`MCU_LcdSettings`](doxy-MCU_LcdSettings.md#mcu_lcdsettings) | [`lcd_settings`](#lcd_settings)  | LCD brightness and power saving settings. |
| [`u16`](../api.md#u16) | [`local_friend_code_counter`](#local_friend_code_counter)  | Local friend code counter. Used to generate local friend codes. |
| [`u16`](../api.md#u16) | [`uuid_clock_sequence`](#uuid_clock_sequence)  | Clock sequence used to generate UUIDs in ACT. |
| [`u8`](../api.md#u8) | [`unused0`](#unused0)  |  |
| [`MCU_PlayTimeStorageArea`](doxy-MCU_PlayTimeStorageArea.md#mcu_playtimestoragearea) | [`playtime_area`](#playtime_area)  | Area of MCU storage area used by PTM. |

---

{#firm_flags}

### firm_flags

```cpp
u8 firm_flags
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:308

See [MCU_FirmFlags](../api.md#mcu_firmflags).

---

{#lcd_settings}

### lcd_settings

```cpp
MCU_LcdSettings lcd_settings
```

Type: [`MCU_LcdSettings`](doxy-MCU_LcdSettings.md#mcu_lcdsettings)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:309

LCD brightness and power saving settings.

---

{#local_friend_code_counter}

### local_friend_code_counter

```cpp
u16 local_friend_code_counter
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:310

Local friend code counter. Used to generate local friend codes.

---

{#uuid_clock_sequence}

### uuid_clock_sequence

```cpp
u16 uuid_clock_sequence
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:311

Clock sequence used to generate UUIDs in ACT.

---

{#unused0}

### unused0

```cpp
u8 unused0[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:312

---

{#playtime_area}

### playtime_area

```cpp
MCU_PlayTimeStorageArea playtime_area
```

Type: [`MCU_PlayTimeStorageArea`](doxy-MCU_PlayTimeStorageArea.md#mcu_playtimestoragearea)

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:313

Area of MCU storage area used by PTM.

