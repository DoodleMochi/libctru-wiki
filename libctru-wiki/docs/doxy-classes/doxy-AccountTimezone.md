{#accounttimezone}

# AccountTimezone

```cpp
#include <act.h>
```

```cpp
struct AccountTimezone
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:176

Account Timezone structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`timezoneArea`](#timezonearea)  |  |
| `char` | [`pad`](#pad-6)  |  |
| `char` | [`timezoneId`](#timezoneid)  |  |
| `char` | [`pad2`](#pad2-4)  |  |
| [`s64`](api.md#s64) | [`utcOffset`](#utcoffset)  |  |

---

{#timezonearea}

### timezoneArea

```cpp
char timezoneArea[0x40+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:178

---

{#pad-6}

### pad

```cpp
char pad[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:179

---

{#timezoneid}

### timezoneId

```cpp
char timezoneId[0x40+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:180

---

{#pad2-4}

### pad2

```cpp
char pad2[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:181

---

{#utcoffset}

### utcOffset

```cpp
s64 utcOffset
```

Type: [`s64`](api.md#s64)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:182

