{#udsnetworkstruct}

# udsNetworkStruct

```cpp
#include <uds.h>
```

```cpp
struct udsNetworkStruct
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:61

Network struct stored as big-endian.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`host_macaddress`](#host_macaddress)  |  |
| [`u8`](../api.md#u8) | [`channel`](#channel)  |  |
| [`u8`](../api.md#u8) | [`pad_x7`](#pad_x7)  |  |
| [`u8`](../api.md#u8) | [`initialized_flag`](#initialized_flag)  |  |
| [`u8`](../api.md#u8) | [`unk_x9`](#unk_x9)  |  |
| [`u8`](../api.md#u8) | [`oui_value`](#oui_value)  |  |
| [`u8`](../api.md#u8) | [`oui_type`](#oui_type)  |  |
| [`u32`](../api.md#u32) | [`wlancommID`](#wlancommid)  |  |
| [`u8`](../api.md#u8) | [`id8`](#id8)  |  |
| [`u8`](../api.md#u8) | [`unk_x15`](#unk_x15)  |  |
| [`u16`](../api.md#u16) | [`attributes`](#attributes)  |  |
| [`u32`](../api.md#u32) | [`networkID`](#networkid)  |  |
| [`u8`](../api.md#u8) | [`total_nodes`](#total_nodes)  |  |
| [`u8`](../api.md#u8) | [`max_nodes`](#max_nodes)  |  |
| [`u8`](../api.md#u8) | [`unk_x1e`](#unk_x1e)  |  |
| [`u8`](../api.md#u8) | [`unk_x1f`](#unk_x1f)  |  |
| [`u8`](../api.md#u8) | [`unk_x20`](#unk_x20)  |  |
| [`u8`](../api.md#u8) | [`appdata_size`](#appdata_size)  |  |
| [`u8`](../api.md#u8) | [`appdata`](#appdata)  |  |

---

{#host_macaddress}

### host_macaddress

```cpp
u8 host_macaddress[6]
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:62

---

{#channel}

### channel

```cpp
u8 channel
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:63

---

{#pad_x7}

### pad_x7

```cpp
u8 pad_x7
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:64

---

{#initialized_flag}

### initialized_flag

```cpp
u8 initialized_flag
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:66

---

{#unk_x9}

### unk_x9

```cpp
u8 unk_x9[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:68

---

{#oui_value}

### oui_value

```cpp
u8 oui_value[3]
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:70

---

{#oui_type}

### oui_type

```cpp
u8 oui_type
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:71

---

{#wlancommid}

### wlancommID

```cpp
u32 wlancommID
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:73

---

{#id8}

### id8

```cpp
u8 id8
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:74

---

{#unk_x15}

### unk_x15

```cpp
u8 unk_x15
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:75

---

{#attributes}

### attributes

```cpp
u16 attributes
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:77

---

{#networkid}

### networkID

```cpp
u32 networkID
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:79

---

{#total_nodes}

### total_nodes

```cpp
u8 total_nodes
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:81

---

{#max_nodes}

### max_nodes

```cpp
u8 max_nodes
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:82

---

{#unk_x1e}

### unk_x1e

```cpp
u8 unk_x1e
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:83

---

{#unk_x1f}

### unk_x1f

```cpp
u8 unk_x1f
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:84

---

{#unk_x20}

### unk_x20

```cpp
u8 unk_x20[0x1f]
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:85

---

{#appdata_size}

### appdata_size

```cpp
u8 appdata_size
```

Type: [`u8`](../api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:87

---

{#appdata}

### appdata

```cpp
u8 appdata[0xc8]
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:88

