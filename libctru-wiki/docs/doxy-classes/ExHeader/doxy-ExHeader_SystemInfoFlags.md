{#exheader_systeminfoflags}

# ExHeader_SystemInfoFlags

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_SystemInfoFlags
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:73

The system info flags and remaster version of a title.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`reserved`](#reserved-12)  | Reserved. |
| `bool` | [`compress_exefs_code`](#compress_exefs_code)  | Whether the ExeFS's .code section is compressed. |
| `bool` | [`is_sd_application`](#is_sd_application)  | Whether the title is meant to be used on an SD card. |
| [`u16`](../api.md#u16) | [`remaster_version`](#remaster_version)  | Remaster version. |

---

{#reserved-12}

### reserved

```cpp
u8 reserved[5]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:75

Reserved.

---

{#compress_exefs_code}

### compress_exefs_code

```cpp
bool compress_exefs_code
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:76

Whether the ExeFS's .code section is compressed.

---

{#is_sd_application}

### is_sd_application

```cpp
bool is_sd_application
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:77

Whether the title is meant to be used on an SD card.

---

{#remaster_version}

### remaster_version

```cpp
u16 remaster_version
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:78

Remaster version.

