{#exceptionevent}

# ExceptionEvent

```cpp
#include <svc.h>
```

```cpp
struct ExceptionEvent
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:384

Event relating to exceptions.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `ExceptionEventType` | [`type`](#type-6)  | Type of event. See ExceptionEventType. |
| [`u32`](api.md#u32) | [`address`](#address)  | Address of the exception. |
| `union ExceptionEvent::@314336177274337066220134273166106352213331162255` | [`@347310002320225371110302172166300207035325343027`](#347310002320225371110302172166300207035325343027)  |  |

---

{#type-6}

### type

```cpp
ExceptionEventType type
```

Type: `ExceptionEventType`

Defined in C:/devkitPro/libctru/include/3ds/svc.h:385

Type of event. See ExceptionEventType.

---

{#address}

### address

```cpp
u32 address
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:386

Address of the exception.

---

{#347310002320225371110302172166300207035325343027}

### @347310002320225371110302172166300207035325343027

```cpp
union ExceptionEvent::@314336177274337066220134273166106352213331162255 @347310002320225371110302172166300207035325343027
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:392

