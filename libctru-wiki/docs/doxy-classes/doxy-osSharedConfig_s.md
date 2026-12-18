{#ossharedconfig_s}

# osSharedConfig_s

```cpp
#include <os.h>
```

```cpp
struct osSharedConfig_s
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:111

Shared system configuration page structure (read-only or read-write depending on exheader).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`vu32`](api.md#vu32) | [`timeref_cnt`](#timeref_cnt)  |  |
| [`u8`](api.md#u8) | [`running_hw`](#running_hw)  |  |
| [`u8`](api.md#u8) | [`mcu_hwinfo`](#mcu_hwinfo)  |  |
| [`u8`](api.md#u8) | [`unk_0x06`](#unk_0x06)  |  |
| volatile [`osTimeRef_s`](doxy-osTimeRef_s.md#ostimeref_s) | [`timeref`](#timeref)  |  |
| [`u8`](api.md#u8) | [`wifi_macaddr`](#wifi_macaddr)  |  |
| [`vu8`](api.md#vu8) | [`wifi_strength`](#wifi_strength)  |  |
| [`vu8`](api.md#vu8) | [`network_state`](#network_state)  |  |
| [`u8`](api.md#u8) | [`unk_0x68`](#unk_0x68)  |  |
| `volatile float` | [`slider_3d`](#slider_3d)  |  |
| [`vu8`](api.md#vu8) | [`led_3d`](#led_3d)  |  |
| [`vu8`](api.md#vu8) | [`led_battery`](#led_battery)  |  |
| [`vu8`](api.md#vu8) | [`unk_flag`](#unk_flag)  |  |
| [`u8`](api.md#u8) | [`unk_0x87`](#unk_0x87)  |  |
| [`u8`](api.md#u8) | [`unk_0x88`](#unk_0x88)  |  |
| [`vu64`](api.md#vu64) | [`menu_tid`](#menu_tid)  |  |
| [`vu64`](api.md#vu64) | [`cur_menu_tid`](#cur_menu_tid)  |  |
| [`u8`](api.md#u8) | [`unk_0xB0`](#unk_0xb0)  |  |
| [`vu8`](api.md#vu8) | [`headset_connected`](#headset_connected)  |  |

---

{#timeref_cnt}

### timeref_cnt

```cpp
vu32 timeref_cnt
```

Type: [`vu32`](api.md#vu32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:113

---

{#running_hw}

### running_hw

```cpp
u8 running_hw
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:114

---

{#mcu_hwinfo}

### mcu_hwinfo

```cpp
u8 mcu_hwinfo
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:115

---

{#unk_0x06}

### unk_0x06

```cpp
u8 unk_0x06[0x1A]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:116

---

{#timeref}

### timeref

```cpp
volatile osTimeRef_s timeref[2]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:117

---

{#wifi_macaddr}

### wifi_macaddr

```cpp
u8 wifi_macaddr[6]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:118

---

{#wifi_strength}

### wifi_strength

```cpp
vu8 wifi_strength
```

Type: [`vu8`](api.md#vu8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:119

---

{#network_state}

### network_state

```cpp
vu8 network_state
```

Type: [`vu8`](api.md#vu8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:120

---

{#unk_0x68}

### unk_0x68

```cpp
u8 unk_0x68[0x18]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:121

---

{#slider_3d}

### slider_3d

```cpp
volatile float slider_3d
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:122

---

{#led_3d}

### led_3d

```cpp
vu8 led_3d
```

Type: [`vu8`](api.md#vu8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:123

---

{#led_battery}

### led_battery

```cpp
vu8 led_battery
```

Type: [`vu8`](api.md#vu8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:124

---

{#unk_flag}

### unk_flag

```cpp
vu8 unk_flag
```

Type: [`vu8`](api.md#vu8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:125

---

{#unk_0x87}

### unk_0x87

```cpp
u8 unk_0x87
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:126

---

{#unk_0x88}

### unk_0x88

```cpp
u8 unk_0x88[0x18]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:127

---

{#menu_tid}

### menu_tid

```cpp
vu64 menu_tid
```

Type: [`vu64`](api.md#vu64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:128

---

{#cur_menu_tid}

### cur_menu_tid

```cpp
vu64 cur_menu_tid
```

Type: [`vu64`](api.md#vu64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:129

---

{#unk_0xb0}

### unk_0xB0

```cpp
u8 unk_0xB0[0x10]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:130

---

{#headset_connected}

### headset_connected

```cpp
vu8 headset_connected
```

Type: [`vu8`](api.md#vu8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:131

