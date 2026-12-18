{#accountinfo}

# AccountInfo

```cpp
#include <act.h>
```

```cpp
struct AccountInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:162

Account info structure.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`persistentId`](#persistentid)  |  |
| [`u8`](api.md#u8) | [`pad`](#pad-2)  |  |
| [`u64`](api.md#u64) | [`transferableIdBase`](#transferableidbase)  |  |
| [`CFLStoreData`](doxy-CFLStoreData.md#cflstoredata) | [`mii`](#mii-1)  |  |
| `MiiScreenName` | [`screenName`](#screenname-1)  |  |
| `char` | [`accountId`](#accountid)  |  |
| [`u8`](api.md#u8) | [`pad2`](#pad2-2)  |  |
| [`BirthDate`](doxy-BirthDate.md#birthdate) | [`birthDate`](#birthdate-1)  |  |
| [`u32`](api.md#u32) | [`principalId`](#principalid-1)  |  |

---

{#persistentid}

### persistentId

```cpp
u32 persistentId
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:164

---

{#pad-2}

### pad

```cpp
u8 pad[4]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:165

---

{#transferableidbase}

### transferableIdBase

```cpp
u64 transferableIdBase
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:166

---

{#mii-1}

### mii

```cpp
CFLStoreData mii
```

Type: [`CFLStoreData`](doxy-CFLStoreData.md#cflstoredata)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:167

---

{#screenname-1}

### screenName

```cpp
MiiScreenName screenName
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:168

---

{#accountid}

### accountId

```cpp
char accountId[ACCOUNT_ID_LEN]
```

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:169

---

{#pad2-2}

### pad2

```cpp
u8 pad2
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:170

---

{#birthdate-1}

### birthDate

```cpp
BirthDate birthDate
```

Type: [`BirthDate`](doxy-BirthDate.md#birthdate)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:171

---

{#principalid-1}

### principalId

```cpp
u32 principalId
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/act.h:172

