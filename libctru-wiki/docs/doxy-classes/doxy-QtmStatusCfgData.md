{#qtmstatuscfgdata}

# QtmStatusCfgData

```cpp
#include <qtm.h>
```

```cpp
struct QtmStatusCfgData
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:98

QTM status data (fully enabled/SS3D disabled) in `cfg`. Usually all-zero on N2DSXL.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`QtmStatus`](api.md#qtmstatus) | [`defaultStats`](#defaultstats)  | QTM status at boot (fully enabled or SS3D disabled). |
| [`u8`](api.md#u8) | [`gvLoadMode`](#gvloadmode)  | "Global variable" (.data) section load mode? Unused. From CTRAging: |
| [`u8`](api.md#u8) | [`_padding`](#_padding-2)  | Padding. |

---

{#defaultstats}

### defaultStats

```cpp
QtmStatus defaultStats
```

Type: [`QtmStatus`](api.md#qtmstatus)

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:99

QTM status at boot (fully enabled or SS3D disabled).

---

{#gvloadmode}

### gvLoadMode

```cpp
u8 gvLoadMode
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:108

"Global variable" (.data) section load mode? Unused. From CTRAging:

* 0: "normal"
* 1: "single reacq"
* 2: "double reacq"
* 3/4/5: "w2w copy 1/10/100"

---

{#_padding-2}

### _padding

```cpp
u8 _padding[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/qtm.h:109

Padding.

