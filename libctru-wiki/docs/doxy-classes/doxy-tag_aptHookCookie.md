{#tag_apthookcookie}

# tag_aptHookCookie

```cpp
#include <apt.h>
```

```cpp
struct tag_aptHookCookie
```

Defined in C:/devkitPro/libctru/include/3ds/services/apt.h:129

APT hook cookie.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| struct [`tag_aptHookCookie`](#tag_apthookcookie) * | [`next`](#next-3)  | Next cookie. |
| [`aptHookFn`](api.md#apthookfn) | [`callback`](#callback-1)  | Hook callback. |
| `void *` | [`param`](#param-1)  | Callback parameter. |

---

{#next-3}

### next

```cpp
struct tag_aptHookCookie * next
```

Type: struct [`tag_aptHookCookie`](#tag_apthookcookie) *

Defined in C:/devkitPro/libctru/include/3ds/services/apt.h:131

Next cookie.

---

{#callback-1}

### callback

```cpp
aptHookFn callback
```

Type: [`aptHookFn`](api.md#apthookfn)

Defined in C:/devkitPro/libctru/include/3ds/services/apt.h:132

Hook callback.

---

{#param-1}

### param

```cpp
void * param
```

Defined in C:/devkitPro/libctru/include/3ds/services/apt.h:133

Callback parameter.

