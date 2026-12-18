{#os_versionbin}

# OS_VersionBin

```cpp
#include <os.h>
```

```cpp
struct OS_VersionBin
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:142

[OS_VersionBin](#os_versionbin). Format of the system version: "<major>.<minor>.<build>-<nupver><region>".

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](api.md#u8) | [`build`](#build)  |  |
| [`u8`](api.md#u8) | [`minor`](#minor)  |  |
| [`u8`](api.md#u8) | [`mainver`](#mainver)  |  |
| [`u8`](api.md#u8) | [`reserved_x3`](#reserved_x3)  |  |
| `char` | [`region`](#region-1)  |  |
| [`u8`](api.md#u8) | [`reserved_x5`](#reserved_x5)  |  |

---

{#build}

### build

```cpp
u8 build
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:144

---

{#minor}

### minor

```cpp
u8 minor
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:145

---

{#mainver}

### mainver

```cpp
u8 mainver
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:146

---

{#reserved_x3}

### reserved_x3

```cpp
u8 reserved_x3
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/os.h:147

---

{#region-1}

### region

```cpp
char region
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:148

---

{#reserved_x5}

### reserved_x5

```cpp
u8 reserved_x5[0x3]
```

Defined in C:/devkitPro/libctru/include/3ds/os.h:149

