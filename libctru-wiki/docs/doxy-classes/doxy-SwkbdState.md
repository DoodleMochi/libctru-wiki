{#swkbdstate}

# SwkbdState

```cpp
#include <swkbd.h>
```

```cpp
struct SwkbdState
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:140

Software keyboard parameter structure, it shouldn't be modified directly.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `int` | [`type`](#type-3)  |  |
| `int` | [`num_buttons_m1`](#num_buttons_m1)  |  |
| `int` | [`valid_input`](#valid_input)  |  |
| `int` | [`password_mode`](#password_mode)  |  |
| `int` | [`is_parental_screen`](#is_parental_screen)  |  |
| `int` | [`darken_top_screen`](#darken_top_screen)  |  |
| [`u32`](api.md#u32) | [`filter_flags`](#filter_flags)  |  |
| [`u32`](api.md#u32) | [`save_state_flags`](#save_state_flags)  |  |
| [`u16`](api.md#u16) | [`max_text_len`](#max_text_len)  |  |
| [`u16`](api.md#u16) | [`dict_word_count`](#dict_word_count)  |  |
| [`u16`](api.md#u16) | [`max_digits`](#max_digits)  |  |
| [`u16`](api.md#u16) | [`button_text`](#button_text)  |  |
| [`u16`](api.md#u16) | [`numpad_keys`](#numpad_keys)  |  |
| [`u16`](api.md#u16) | [`hint_text`](#hint_text)  |  |
| `bool` | [`predictive_input`](#predictive_input)  |  |
| `bool` | [`multiline`](#multiline)  |  |
| `bool` | [`fixed_width`](#fixed_width)  |  |
| `bool` | [`allow_home`](#allow_home)  |  |
| `bool` | [`allow_reset`](#allow_reset)  |  |
| `bool` | [`allow_power`](#allow_power)  |  |
| `bool` | [`unknown`](#unknown)  |  |
| `bool` | [`default_qwerty`](#default_qwerty)  |  |
| `bool` | [`button_submits_text`](#button_submits_text)  |  |
| [`u16`](api.md#u16) | [`language`](#language-1)  |  |
| `int` | [`initial_text_offset`](#initial_text_offset)  |  |
| `int` | [`dict_offset`](#dict_offset)  |  |
| `int` | [`initial_status_offset`](#initial_status_offset)  |  |
| `int` | [`initial_learning_offset`](#initial_learning_offset)  |  |
| `size_t` | [`shared_memory_size`](#shared_memory_size)  |  |
| [`u32`](api.md#u32) | [`version`](#version-2)  |  |
| [`SwkbdResult`](api.md#swkbdresult) | [`result`](#result)  |  |
| `int` | [`status_offset`](#status_offset)  |  |
| `int` | [`learning_offset`](#learning_offset)  |  |
| `int` | [`text_offset`](#text_offset)  |  |
| [`u16`](api.md#u16) | [`text_length`](#text_length)  |  |
| `int` | [`callback_result`](#callback_result)  |  |
| [`u16`](api.md#u16) | [`callback_msg`](#callback_msg)  |  |
| `bool` | [`skip_at_check`](#skip_at_check)  |  |
| `union SwkbdState::@230364124361215215130206312343357036144012167355` | [`@210227231364136336112260112074257307154253365363`](#210227231364136336112260112074257307154253365363)  |  |

---

{#type-3}

### type

```cpp
int type
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:142

---

{#num_buttons_m1}

### num_buttons_m1

```cpp
int num_buttons_m1
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:143

---

{#valid_input}

### valid_input

```cpp
int valid_input
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:144

---

{#password_mode}

### password_mode

```cpp
int password_mode
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:145

---

{#is_parental_screen}

### is_parental_screen

```cpp
int is_parental_screen
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:146

---

{#darken_top_screen}

### darken_top_screen

```cpp
int darken_top_screen
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:147

---

{#filter_flags}

### filter_flags

```cpp
u32 filter_flags
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:148

---

{#save_state_flags}

### save_state_flags

```cpp
u32 save_state_flags
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:149

---

{#max_text_len}

### max_text_len

```cpp
u16 max_text_len
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:150

---

{#dict_word_count}

### dict_word_count

```cpp
u16 dict_word_count
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:151

---

{#max_digits}

### max_digits

```cpp
u16 max_digits
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:152

---

{#button_text}

### button_text

```cpp
u16 button_text[3][SWKBD_MAX_BUTTON_TEXT_LEN+1]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:153

---

{#numpad_keys}

### numpad_keys

```cpp
u16 numpad_keys[2]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:154

---

{#hint_text}

### hint_text

```cpp
u16 hint_text[SWKBD_MAX_HINT_TEXT_LEN+1]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:155

---

{#predictive_input}

### predictive_input

```cpp
bool predictive_input
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:156

---

{#multiline}

### multiline

```cpp
bool multiline
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:157

---

{#fixed_width}

### fixed_width

```cpp
bool fixed_width
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:158

---

{#allow_home}

### allow_home

```cpp
bool allow_home
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:159

---

{#allow_reset}

### allow_reset

```cpp
bool allow_reset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:160

---

{#allow_power}

### allow_power

```cpp
bool allow_power
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:161

---

{#unknown}

### unknown

```cpp
bool unknown
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:162

---

{#default_qwerty}

### default_qwerty

```cpp
bool default_qwerty
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:163

---

{#button_submits_text}

### button_submits_text

```cpp
bool button_submits_text[4]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:164

---

{#language-1}

### language

```cpp
u16 language
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:165

---

{#initial_text_offset}

### initial_text_offset

```cpp
int initial_text_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:166

---

{#dict_offset}

### dict_offset

```cpp
int dict_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:167

---

{#initial_status_offset}

### initial_status_offset

```cpp
int initial_status_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:168

---

{#initial_learning_offset}

### initial_learning_offset

```cpp
int initial_learning_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:169

---

{#shared_memory_size}

### shared_memory_size

```cpp
size_t shared_memory_size
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:170

---

{#version-2}

### version

```cpp
u32 version
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:171

---

{#result}

### result

```cpp
SwkbdResult result
```

Type: [`SwkbdResult`](api.md#swkbdresult)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:172

---

{#status_offset}

### status_offset

```cpp
int status_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:173

---

{#learning_offset}

### learning_offset

```cpp
int learning_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:174

---

{#text_offset}

### text_offset

```cpp
int text_offset
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:175

---

{#text_length}

### text_length

```cpp
u16 text_length
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:176

---

{#callback_result}

### callback_result

```cpp
int callback_result
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:177

---

{#callback_msg}

### callback_msg

```cpp
u16 callback_msg[SWKBD_MAX_CALLBACK_MSG_LEN+1]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:178

---

{#skip_at_check}

### skip_at_check

```cpp
bool skip_at_check
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:179

---

{#210227231364136336112260112074257307154253365363}

### @210227231364136336112260112074257307154253365363

```cpp
union SwkbdState::@230364124361215215130206312343357036144012167355 @210227231364136336112260112074257307154253365363
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:184

