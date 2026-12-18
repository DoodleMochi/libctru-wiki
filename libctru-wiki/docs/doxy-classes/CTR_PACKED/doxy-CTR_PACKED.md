{#ctr_packed}

# CTR_PACKED

```cpp
#include <mii.h>
```

```cpp
struct CTR_PACKED
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:16

Shared Base Mii struct.

Ext save data information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`version`](#version-5)  | Always 3. |
| `struct CTR_PACKED::@062056026034100005114301025271335104123360256004` | [`mii_options`](#mii_options)  |  |
| `struct CTR_PACKED::@046164115275271373316027156007357115373302364317` | [`mii_pos`](#mii_pos)  |  |
| `struct CTR_PACKED::@356034171161061020251141305164147231236353076343` | [`console_identity`](#console_identity)  |  |
| [`u64`](../api.md#u64) | [`system_id`](#system_id)  | Identifies the system that the Mii was created on (Determines pants). |
| [`u32`](../api.md#u32) | [`mii_id`](#mii_id)  | ID of Mii. |
| [`u8`](../api.md#u8) | [`mac`](#mac)  | Creator's system's full MAC address. |
| [`u8`](../api.md#u8) | [`pad`](#pad-9)  | Padding. |
| `struct CTR_PACKED::@104002046042122345113143224006277250226003062047` | [`mii_details`](#mii_details)  |  |
| [`u16`](../api.md#u16) | [`mii_name`](#mii_name)  | Name of Mii (Encoded using UTF16). |
| [`u8`](../api.md#u8) | [`height`](#height-3)  | How tall the Mii is. |
| [`u8`](../api.md#u8) | [`width`](#width-6)  | How wide the Mii is. |
| `struct CTR_PACKED::@160215351302117001071256007105006066066162146010` | [`face_style`](#face_style)  |  |
| `struct CTR_PACKED::@031300366334031201256004101331356275377003103014` | [`face_details`](#face_details)  |  |
| [`u8`](../api.md#u8) | [`hair_style`](#hair_style)  |  |
| `struct CTR_PACKED::@104121351243107062323331363326362365256303115365` | [`hair_details`](#hair_details)  |  |
| `struct CTR_PACKED::@367100032261164252111363301330321303325015060201` | [`eye_details`](#eye_details)  |  |
| `struct CTR_PACKED::@225230263152313174277150316365003173350234244111` | [`eyebrow_details`](#eyebrow_details)  |  |
| `struct CTR_PACKED::@167276237102113163026035030352125116162157062002` | [`nose_details`](#nose_details)  |  |
| `struct CTR_PACKED::@325166057060332050244022304255237223116164370251` | [`mouth_details`](#mouth_details)  |  |
| `struct CTR_PACKED::@176277172155236376276303340161131314253205320077` | [`mustache_details`](#mustache_details)  |  |
| `struct CTR_PACKED::@046347162301127130340174110360321016020223061226` | [`beard_details`](#beard_details)  |  |
| `struct CTR_PACKED::@246035275225137311025351360375116024237054104224` | [`glasses_details`](#glasses_details)  |  |
| `struct CTR_PACKED::@202040050344114262076323100223270152163260162264` | [`mole_details`](#mole_details)  |  |
| [`u16`](../api.md#u16) | [`author_name`](#author_name)  | Name of Mii's author (Encoded using UTF16). |
| [`FS_MediaType`](../api.md#fs_mediatype) | [`mediaType`](#mediatype-1)  | Media type. |
| [`u8`](../api.md#u8) | [`unknown`](#unknown-1)  | Unknown. |
| [`u16`](../api.md#u16) | [`reserved1`](#reserved1)  | Reserved. |
| [`u64`](../api.md#u64) | [`saveId`](#saveid)  | Save ID. |
| [`u32`](../api.md#u32) | [`reserved2`](#reserved2)  | Reserved. |

---

{#version-5}

### version

```cpp
u8 version
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:18

Always 3.

---

{#mii_options}

### mii_options

```cpp
struct CTR_PACKED::@062056026034100005114301025271335104123360256004 mii_options
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:28

---

{#mii_pos}

### mii_pos

```cpp
struct CTR_PACKED::@046164115275271373316027156007357115373302364317 mii_pos
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:35

---

{#console_identity}

### console_identity

```cpp
struct CTR_PACKED::@356034171161061020251141305164147231236353076343 console_identity
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:43

---

{#system_id}

### system_id

```cpp
u64 system_id
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:45

Identifies the system that the Mii was created on (Determines pants).

---

{#mii_id}

### mii_id

```cpp
u32 mii_id
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:46

ID of Mii.

---

{#mac}

### mac

```cpp
u8 mac[6]
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:47

Creator's system's full MAC address.

---

{#pad-9}

### pad

```cpp
u8 pad[2]
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:48

Padding.

---

{#mii_details}

### mii_details

```cpp
struct CTR_PACKED::@104002046042122345113143224006277250226003062047 mii_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:58

---

{#mii_name}

### mii_name

```cpp
u16 mii_name[10]
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:60

Name of Mii (Encoded using UTF16).

---

{#height-3}

### height

```cpp
u8 height
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:61

How tall the Mii is.

---

{#width-6}

### width

```cpp
u8 width
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:62

How wide the Mii is.

---

{#face_style}

### face_style

```cpp
struct CTR_PACKED::@160215351302117001071256007105006066066162146010 face_style
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:70

---

{#face_details}

### face_details

```cpp
struct CTR_PACKED::@031300366334031201256004101331356275377003103014 face_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:77

---

{#hair_style}

### hair_style

```cpp
u8 hair_style
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:79

---

{#hair_details}

### hair_details

```cpp
struct CTR_PACKED::@104121351243107062323331363326362365256303115365 hair_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:87

---

{#eye_details}

### eye_details

```cpp
struct CTR_PACKED::@367100032261164252111363301330321303325015060201 eye_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:100

---

{#eyebrow_details}

### eyebrow_details

```cpp
struct CTR_PACKED::@225230263152313174277150316365003173350234244111 eyebrow_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:114

---

{#nose_details}

### nose_details

```cpp
struct CTR_PACKED::@167276237102113163026035030352125116162157062002 nose_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:123

---

{#mouth_details}

### mouth_details

```cpp
struct CTR_PACKED::@325166057060332050244022304255237223116164370251 mouth_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:132

---

{#mustache_details}

### mustache_details

```cpp
struct CTR_PACKED::@176277172155236376276303340161131314253205320077 mustache_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:140

---

{#beard_details}

### beard_details

```cpp
struct CTR_PACKED::@046347162301127130340174110360321016020223061226 beard_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:150

---

{#glasses_details}

### glasses_details

```cpp
struct CTR_PACKED::@246035275225137311025351360375116024237054104224 glasses_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:159

---

{#mole_details}

### mole_details

```cpp
struct CTR_PACKED::@202040050344114262076323100223270152163260162264 mole_details
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:169

---

{#author_name}

### author_name

```cpp
u16 author_name[10]
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:171

Name of Mii's author (Encoded using UTF16).

---

{#mediatype-1}

### mediaType

```cpp
FS_MediaType mediaType
```

Type: [`FS_MediaType`](../api.md#fs_mediatype)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:207

Media type.

---

{#unknown-1}

### unknown

```cpp
u8 unknown
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:208

Unknown.

---

{#reserved1}

### reserved1

```cpp
u16 reserved1
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:209

Reserved.

---

{#saveid}

### saveId

```cpp
u64 saveId
```

Type: [`u64`](../api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:210

Save ID.

---

{#reserved2}

### reserved2

```cpp
u32 reserved2
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:211

Reserved.

