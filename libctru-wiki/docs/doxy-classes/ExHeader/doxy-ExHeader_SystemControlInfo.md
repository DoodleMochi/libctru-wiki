{#exheader_systemcontrolinfo}

# ExHeader_SystemControlInfo

```cpp
#include <exheader.h>
```

```cpp
struct ExHeader_SystemControlInfo
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:111

The code set info, dependencies and system info of a title (SCI).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`ExHeader_CodeSetInfo`](doxy-ExHeader_CodeSetInfo.md#exheader_codesetinfo) | [`codeset_info`](#codeset_info)  | Code set info, see [ExHeader_CodeSetInfo](doxy-ExHeader_CodeSetInfo.md#exheader_codesetinfo). |
| [`u64`](../api.md#u64) | [`dependencies`](#dependencies)  | Title IDs of the titles that this program depends on. |
| [`ExHeader_SystemInfo`](doxy-ExHeader_SystemInfo.md#exheader_systeminfo) | [`system_info`](#system_info)  | System info, see [ExHeader_SystemInfo](doxy-ExHeader_SystemInfo.md#exheader_systeminfo). |

---

{#codeset_info}

### codeset_info

```cpp
ExHeader_CodeSetInfo codeset_info
```

Type: [`ExHeader_CodeSetInfo`](doxy-ExHeader_CodeSetInfo.md#exheader_codesetinfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:113

Code set info, see [ExHeader_CodeSetInfo](doxy-ExHeader_CodeSetInfo.md#exheader_codesetinfo).

---

{#dependencies}

### dependencies

```cpp
u64 dependencies[48]
```

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:114

Title IDs of the titles that this program depends on.

---

{#system_info}

### system_info

```cpp
ExHeader_SystemInfo system_info
```

Type: [`ExHeader_SystemInfo`](doxy-ExHeader_SystemInfo.md#exheader_systeminfo)

Defined in C:/devkitPro/libctru/include/3ds/exheader.h:115

System info, see [ExHeader_SystemInfo](doxy-ExHeader_SystemInfo.md#exheader_systeminfo).

