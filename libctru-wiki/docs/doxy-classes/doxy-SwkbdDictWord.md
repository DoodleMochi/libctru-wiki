{#swkbddictword}

# SwkbdDictWord

```cpp
#include <swkbd.h>
```

```cpp
struct SwkbdDictWord
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:113

Keyboard dictionary word for predictive input.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](api.md#u16) | [`reading`](#reading)  | Reading of the word (that is, the string that needs to be typed). |
| [`u16`](api.md#u16) | [`word`](#word)  | Spelling of the word. |
| [`u8`](api.md#u8) | [`language`](#language-2)  | Language the word applies to. |
| `bool` | [`all_languages`](#all_languages)  | Specifies if the word applies to all languages. |

---

{#reading}

### reading

```cpp
u16 reading[SWKBD_MAX_WORD_LEN+1]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:115

Reading of the word (that is, the string that needs to be typed).

---

{#word}

### word

```cpp
u16 word[SWKBD_MAX_WORD_LEN+1]
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:116

Spelling of the word.

---

{#language-2}

### language

```cpp
u8 language
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:117

Language the word applies to.

---

{#all_languages}

### all_languages

```cpp
bool all_languages
```

Defined in C:/devkitPro/libctru/include/3ds/applets/swkbd.h:118

Specifies if the word applies to all languages.

