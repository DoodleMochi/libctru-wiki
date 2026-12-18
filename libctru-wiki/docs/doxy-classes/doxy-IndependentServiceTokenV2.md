{#independentservicetokenv2}

# IndependentServiceTokenV2

```cpp
#include <act.h>
```

```cpp
struct IndependentServiceTokenV2
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:294

V2 Independent service token structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `char` | [`token`](#token-1)  | base64 |
| `char` | [`iv`](#iv)  | base64 |
| `char` | [`signature`](#signature-2)  | base64 |
| `NfsTypeStr` | [`nfsTypeStr`](#nfstypestr-1)  |  |

---

{#token-1}

### token

```cpp
char token[0x200+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:296

base64

---

{#iv}

### iv

```cpp
char iv[0x18+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:297

base64

---

{#signature-2}

### signature

```cpp
char signature[0x158+1]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:298

base64

---

{#nfstypestr-1}

### nfsTypeStr

```cpp
NfsTypeStr nfsTypeStr
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:299

