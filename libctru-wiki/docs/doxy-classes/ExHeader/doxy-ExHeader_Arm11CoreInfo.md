{#exheader_arm11coreinfo}

# ExHeader_Arm11CoreInfo

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_Arm11CoreInfo
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:131

The CPU-related and memory-layout-related info of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`core_version`](#core_version)  | The low title ID of the target firmware. |
| `bool` | [`use_cpu_clockrate_804MHz`](#use_cpu_clockrate_804mhz)  | Whether to start the title with the 804MHz clock rate. |
| `bool` | [`enable_l2c`](#enable_l2c)  | Whether to start the title with the L2C-310 enabled enabled. |
| [`u8`](../api.md#u8) | [`flag1_unused`](#flag1_unused)  | Unused. |
| [`SystemMode`](../api.md#systemmode) | [`n3ds_system_mode`](#n3ds_system_mode)  | The system mode to use on N3DS. |
| [`u8`](../api.md#u8) | [`flag2_unused`](#flag2_unused)  | Unused. |
| [`u8`](../api.md#u8) | [`ideal_processor`](#ideal_processor)  | The ideal processor to start the title on. |
| [`u8`](../api.md#u8) | [`affinity_mask`](#affinity_mask)  | The affinity mask of the title. |
| [`SystemMode`](../api.md#systemmode) | [`o3ds_system_mode`](#o3ds_system_mode)  | The system mode to use on N3DS. |
| [`u8`](../api.md#u8) | [`priority`](#priority-1)  | The priority of the title's main thread. |

---

{#core_version}

### core_version

```cpp
u32 core_version
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:133

The low title ID of the target firmware.

---

{#use_cpu_clockrate_804mhz}

### use_cpu_clockrate_804MHz

```cpp
bool use_cpu_clockrate_804MHz
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:134

Whether to start the title with the 804MHz clock rate.

---

{#enable_l2c}

### enable_l2c

```cpp
bool enable_l2c
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:135

Whether to start the title with the L2C-310 enabled enabled.

---

{#flag1_unused}

### flag1_unused

```cpp
u8 flag1_unused
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:136

Unused.

---

{#n3ds_system_mode}

### n3ds_system_mode

```cpp
SystemMode n3ds_system_mode
```

Type: [`SystemMode`](../api.md#systemmode)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:137

The system mode to use on N3DS.

---

{#flag2_unused}

### flag2_unused

```cpp
u8 flag2_unused
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:138

Unused.

---

{#ideal_processor}

### ideal_processor

```cpp
u8 ideal_processor
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:139

The ideal processor to start the title on.

---

{#affinity_mask}

### affinity_mask

```cpp
u8 affinity_mask
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:140

The affinity mask of the title.

---

{#o3ds_system_mode}

### o3ds_system_mode

```cpp
SystemMode o3ds_system_mode
```

Type: [`SystemMode`](../api.md#systemmode)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:141

The system mode to use on N3DS.

---

{#priority-1}

### priority

```cpp
u8 priority
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:142

The priority of the title's main thread.

