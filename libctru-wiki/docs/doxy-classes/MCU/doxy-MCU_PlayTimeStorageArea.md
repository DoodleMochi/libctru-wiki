{#mcu_playtimestoragearea}

# MCU_PlayTimeStorageArea

```cpp
#include <mcu_common.h>
```

```cpp
struct MCU_PlayTimeStorageArea
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:283

Section of MCU storage area used by PTM.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`lgy_playtime_data`](#lgy_playtime_data)  | Play time data for DS(i) mode (TWL_FIRM) and GBA Virtual Console (AGB_FIRM) titles. |
| [`u8`](../api.md#u8) | [`tmp_playtime_event`](#tmp_playtime_event)  | Backup playtime event periodically stored by PTM. |
| [`u8`](../api.md#u8) | [`unused1`](#unused1)  |  |

---

{#lgy_playtime_data}

### lgy_playtime_data

```cpp
u8 lgy_playtime_data[0xA8]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:285

Play time data for DS(i) mode (TWL_FIRM) and GBA Virtual Console (AGB_FIRM) titles.

---

{#tmp_playtime_event}

### tmp_playtime_event

```cpp
u8 tmp_playtime_event[12]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:286

Backup playtime event periodically stored by PTM.

---

{#unused1}

### unused1

```cpp
u8 unused1[12]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mcu_common.h:287

