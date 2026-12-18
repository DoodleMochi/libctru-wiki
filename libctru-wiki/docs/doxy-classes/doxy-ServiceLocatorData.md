{#servicelocatordata}

# ServiceLocatorData

```cpp
#include <frd.h>
```

```cpp
struct ServiceLocatorData
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:139

Service Locator Data strcture.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`nascResult`](#nascresult)  | NASC result code for the SVCLOC operation. |
| [`u32`](api.md#u32) | [`httpStatusCode`](#httpstatuscode)  | HTTP status code for the NASC LOGIN operation. |
| `char` | [`serviceHost`](#servicehost)  | Host address of the target service. |
| `char` | [`serviceToken`](#servicetoken-1)  | Token for the target service. |
| [`u8`](api.md#u8) | [`statusData`](#statusdata)  | `statusdata` value from the NASC response data. |
| [`u8`](api.md#u8) | [`padding`](#padding-9)  |  |
| [`u64`](api.md#u64) | [`serverTime`](#servertime)  | NEX timestamp for current server time. |

---

{#nascresult}

### nascResult

```cpp
u32 nascResult
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:141

NASC result code for the SVCLOC operation.

---

{#httpstatuscode}

### httpStatusCode

```cpp
u32 httpStatusCode
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:142

HTTP status code for the NASC LOGIN operation.

---

{#servicehost}

### serviceHost

```cpp
char serviceHost[0x80]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:143

Host address of the target service.

---

{#servicetoken-1}

### serviceToken

```cpp
char serviceToken[0x100]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:144

Token for the target service.

---

{#statusdata}

### statusData

```cpp
u8 statusData
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:145

`statusdata` value from the NASC response data.

---

{#padding-9}

### padding

```cpp
u8 padding[7]
```

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:146

---

{#servertime}

### serverTime

```cpp
u64 serverTime
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/frd.h:147

NEX timestamp for current server time.

