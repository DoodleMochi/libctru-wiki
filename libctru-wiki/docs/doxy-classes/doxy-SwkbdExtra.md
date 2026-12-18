{#swkbdextra}

# SwkbdExtra

```cpp
#include <swkbd.h>
```

```cpp
struct SwkbdExtra
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:129

Internal libctru book-keeping structure for software keyboards.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `const char *` | [`initial_text`](#initial_text)  |  |
| const [`SwkbdDictWord`](doxy-SwkbdDictWord.md#swkbddictword) * | [`dict`](#dict)  |  |
| [`SwkbdStatusData`](doxy-SwkbdStatusData.md#swkbdstatusdata) * | [`status_data`](#status_data)  |  |
| [`SwkbdLearningData`](doxy-SwkbdLearningData.md#swkbdlearningdata) * | [`learning_data`](#learning_data)  |  |
| [`SwkbdCallbackFn`](api.md#swkbdcallbackfn) | [`callback`](#callback)  |  |
| `void *` | [`callback_user`](#callback_user)  |  |

---

{#initial_text}

### initial_text

```cpp
const char * initial_text
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:131

---

{#dict}

### dict

```cpp
const SwkbdDictWord * dict
```

Type: const [`SwkbdDictWord`](doxy-SwkbdDictWord.md#swkbddictword) *

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:132

---

{#status_data}

### status_data

```cpp
SwkbdStatusData * status_data
```

Type: [`SwkbdStatusData`](doxy-SwkbdStatusData.md#swkbdstatusdata) *

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:133

---

{#learning_data}

### learning_data

```cpp
SwkbdLearningData * learning_data
```

Type: [`SwkbdLearningData`](doxy-SwkbdLearningData.md#swkbdlearningdata) *

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:134

---

{#callback}

### callback

```cpp
SwkbdCallbackFn callback
```

Type: [`SwkbdCallbackFn`](api.md#swkbdcallbackfn)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:135

---

{#callback_user}

### callback_user

```cpp
void * callback_user
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:136

