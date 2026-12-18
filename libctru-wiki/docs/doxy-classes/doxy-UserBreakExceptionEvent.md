{#userbreakexceptionevent}

# UserBreakExceptionEvent

```cpp
#include <svc.h>
```

```cpp
struct UserBreakExceptionEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:372

Event relating to svcBreak.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `UserBreakType` | [`type`](#type-16)  | User break type, see UserBreakType. |
| [`u32`](api.md#u32) | [`croInfo`](#croinfo)  | For LOAD_RO and UNLOAD_RO. |
| [`u32`](api.md#u32) | [`croInfoSize`](#croinfosize)  | For LOAD_RO and UNLOAD_RO. |

---

{#type-16}

### type

```cpp
UserBreakType type
```

Type: `UserBreakType`

Defined in C:/devkitPro/libctru/include/3ds/svc.h:373

User break type, see UserBreakType.

---

{#croinfo}

### croInfo

```cpp
u32 croInfo
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:374

For LOAD_RO and UNLOAD_RO.

---

{#croinfosize}

### croInfoSize

```cpp
u32 croInfoSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:375

For LOAD_RO and UNLOAD_RO.

