{#structmii_options}

# [struct].mii_options

```cpp
struct [struct].mii_options
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:21

Mii options.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `bool` | [`allow_copying`](#allow_copying)  | True if copying is allowed. |
| `bool` | [`is_private_name`](#is_private_name)  | Private name? |
| [`u8`](../api.md#u8) | [`region_lock`](#region_lock)  | Region lock (0=no lock, 1=JPN, 2=USA, 3=EUR). |
| [`u8`](../api.md#u8) | [`char_set`](#char_set)  | Character set (0=JPN+USA+EUR, 1=CHN, 2=KOR, 3=TWN). |
| [`u8`](../api.md#u8) | [`_pad`](#_pad)  |  |

---

{#allow_copying}

### allow_copying

```cpp
bool allow_copying
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:23

True if copying is allowed.

---

{#is_private_name}

### is_private_name

```cpp
bool is_private_name
```

Defined in C:/devkitPro/libctru/include/3ds/mii.h:24

Private name?

---

{#region_lock}

### region_lock

```cpp
u8 region_lock
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:25

Region lock (0=no lock, 1=JPN, 2=USA, 3=EUR).

---

{#char_set}

### char_set

```cpp
u8 char_set
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:26

Character set (0=JPN+USA+EUR, 1=CHN, 2=KOR, 3=TWN).

---

{#_pad}

### _pad

```cpp
u8 _pad
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/mii.h:27

