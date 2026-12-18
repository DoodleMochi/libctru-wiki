{#oskernelconfig_s}

# osKernelConfig_s

```cpp
#include <os.h>
```

```cpp
struct osKernelConfig_s
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:78

Kernel configuration page (read-only).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`kernel_ver`](#kernel_ver)  |  |
| [`u32`](api.md#u32) | [`update_flag`](#update_flag)  |  |
| [`u64`](api.md#u64) | [`ns_tid`](#ns_tid)  |  |
| [`u32`](api.md#u32) | [`kernel_syscore_ver`](#kernel_syscore_ver)  |  |
| [`u8`](api.md#u8) | [`env_info`](#env_info)  |  |
| [`u8`](api.md#u8) | [`unit_info`](#unit_info)  |  |
| [`u8`](api.md#u8) | [`boot_env`](#boot_env)  |  |
| [`u8`](api.md#u8) | [`unk_0x17`](#unk_0x17)  |  |
| [`u32`](api.md#u32) | [`kernel_ctrsdk_ver`](#kernel_ctrsdk_ver)  |  |
| [`u32`](api.md#u32) | [`unk_0x1c`](#unk_0x1c)  |  |
| [`u32`](api.md#u32) | [`firmlaunch_flags`](#firmlaunch_flags)  |  |
| [`u8`](api.md#u8) | [`unk_0x24`](#unk_0x24)  |  |
| [`u32`](api.md#u32) | [`app_memtype`](#app_memtype)  |  |
| [`u8`](api.md#u8) | [`unk_0x34`](#unk_0x34)  |  |
| [`u32`](api.md#u32) | [`memregion_sz`](#memregion_sz)  |  |
| [`u8`](api.md#u8) | [`unk_0x4c`](#unk_0x4c)  |  |
| [`u32`](api.md#u32) | [`firm_ver`](#firm_ver)  |  |
| [`u32`](api.md#u32) | [`firm_syscore_ver`](#firm_syscore_ver)  |  |
| [`u32`](api.md#u32) | [`firm_ctrsdk_ver`](#firm_ctrsdk_ver)  |  |

---

{#kernel_ver}

### kernel_ver

```cpp
u32 kernel_ver
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:80

---

{#update_flag}

### update_flag

```cpp
u32 update_flag
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:81

---

{#ns_tid}

### ns_tid

```cpp
u64 ns_tid
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/os.h:82

---

{#kernel_syscore_ver}

### kernel_syscore_ver

```cpp
u32 kernel_syscore_ver
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:83

---

{#env_info}

### env_info

```cpp
u8 env_info
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:84

---

{#unit_info}

### unit_info

```cpp
u8 unit_info
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:85

---

{#boot_env}

### boot_env

```cpp
u8 boot_env
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:86

---

{#unk_0x17}

### unk_0x17

```cpp
u8 unk_0x17
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:87

---

{#kernel_ctrsdk_ver}

### kernel_ctrsdk_ver

```cpp
u32 kernel_ctrsdk_ver
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:88

---

{#unk_0x1c}

### unk_0x1c

```cpp
u32 unk_0x1c
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:89

---

{#firmlaunch_flags}

### firmlaunch_flags

```cpp
u32 firmlaunch_flags
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:90

---

{#unk_0x24}

### unk_0x24

```cpp
u8 unk_0x24[0xc]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:91

---

{#app_memtype}

### app_memtype

```cpp
u32 app_memtype
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:92

---

{#unk_0x34}

### unk_0x34

```cpp
u8 unk_0x34[0xc]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:93

---

{#memregion_sz}

### memregion_sz

```cpp
u32 memregion_sz[3]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:94

---

{#unk_0x4c}

### unk_0x4c

```cpp
u8 unk_0x4c[0x14]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:95

---

{#firm_ver}

### firm_ver

```cpp
u32 firm_ver
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:96

---

{#firm_syscore_ver}

### firm_syscore_ver

```cpp
u32 firm_syscore_ver
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:97

---

{#firm_ctrsdk_ver}

### firm_ctrsdk_ver

```cpp
u32 firm_ctrsdk_ver
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/os.h:98

