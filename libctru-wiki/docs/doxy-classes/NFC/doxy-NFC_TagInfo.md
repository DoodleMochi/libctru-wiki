{#nfc_taginfo}

# NFC_TagInfo

```cpp
struct NFC_TagInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:50

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](../api.md#u16) | [`id_offset_size`](#id_offset_size)  |  |
| [`u8`](../api.md#u8) | [`unk_x2`](#unk_x2)  | "u16 size/offset of the below ID data. Normally this is 0x7. When this is <=10, this field is the size of the below ID data. When this is >10, this is the offset of the 10-byte ID data, relative to structstart+4+<offsetfield-10>. It's unknown in what cases this 10-byte ID data is used." |
| [`u8`](../api.md#u8) | [`unk_x3`](#unk_x3)  |  |
| [`u8`](../api.md#u8) | [`id`](#id-1)  |  |

---

{#id_offset_size}

### id_offset_size

```cpp
u16 id_offset_size
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:51

---

{#unk_x2}

### unk_x2

```cpp
u8 unk_x2
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:52

"u16 size/offset of the below ID data. Normally this is 0x7. When this is <=10, this field is the size of the below ID data. When this is >10, this is the offset of the 10-byte ID data, relative to structstart+4+<offsetfield-10>. It's unknown in what cases this 10-byte ID data is used."

---

{#unk_x3}

### unk_x3

```cpp
u8 unk_x3
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:53

---

{#id-1}

### id

```cpp
u8 id[0x28]
```

Defined in C:/devkitPro/libctru/include/3ds/services/nfc.h:54

