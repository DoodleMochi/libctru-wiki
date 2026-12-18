{#tag_dsphookcookie}

# tag_dspHookCookie

```cpp
#include <dsp.h>
```

```cpp
struct tag_dspHookCookie
```

Defined in C:/devkitPro/libctru/include/3ds/services/dsp.h:28

DSP hook cookie.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| struct [`tag_dspHookCookie`](#tag_dsphookcookie) * | [`next`](#next-4)  | Next cookie. |
| [`dspHookFn`](api.md#dsphookfn) | [`callback`](#callback-2)  | Hook callback. |

---

{#next-4}

### next

```cpp
struct tag_dspHookCookie * next
```

Type: struct [`tag_dspHookCookie`](#tag_dsphookcookie) *

Defined in C:/devkitPro/libctru/include/3ds/services/dsp.h:30

Next cookie.

---

{#callback-2}

### callback

```cpp
dspHookFn callback
```

Type: [`dspHookFn`](api.md#dsphookfn)

Defined in C:/devkitPro/libctru/include/3ds/services/dsp.h:31

Hook callback.

