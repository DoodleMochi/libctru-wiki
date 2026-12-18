{#fs_sdmmcspeedinfo}

# FS_SdMmcSpeedInfo

```cpp
#include <fs.h>
```

```cpp
struct FS_SdMmcSpeedInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:239

SDMC/NAND speed information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `bool` | [`highSpeedModeEnabled`](#highspeedmodeenabled)  | Whether or not High Speed Mode is enabled. |
| `bool` | [`usesHighestClockRate`](#useshighestclockrate)  | Whether or not a clock divider of 2 is being used. |
| [`u16`](../api.md#u16) | [`sdClkCtrl`](#sdclkctrl)  | The value of the SD_CLK_CTRL register. |

---

{#highspeedmodeenabled}

### highSpeedModeEnabled

```cpp
bool highSpeedModeEnabled
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:241

Whether or not High Speed Mode is enabled.

---

{#useshighestclockrate}

### usesHighestClockRate

```cpp
bool usesHighestClockRate
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:242

Whether or not a clock divider of 2 is being used.

---

{#sdclkctrl}

### sdClkCtrl

```cpp
u16 sdClkCtrl
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:243

The value of the SD_CLK_CTRL register.

