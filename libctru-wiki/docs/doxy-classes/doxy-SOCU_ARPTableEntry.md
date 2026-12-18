{#socu_arptableentry}

# SOCU_ARPTableEntry

```cpp
#include <soc.h>
```

```cpp
struct SOCU_ARPTableEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:31

One entry of the ARP table retrieved by using [SOCU_GetNetworkOpt](api.md#socu_getnetworkopt) and [NETOPT_ARP_TABLE](api.md#networkopt).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`unk0`](#unk0)  |  |
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`ip`](#ip-1)  | The IPv4 address associated to the entry. |
| [`u8`](api.md#u8) | [`mac`](#mac-1)  | The MAC address of associated to the entry. |
| [`u8`](api.md#u8) | [`padding`](#padding-10)  |  |

---

{#unk0}

### unk0

```cpp
u32 unk0
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:33

---

{#ip-1}

### ip

```cpp
struct in_addr ip
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:34

The IPv4 address associated to the entry.

---

{#mac-1}

### mac

```cpp
u8 mac[6]
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:35

The MAC address of associated to the entry.

---

{#padding-10}

### padding

```cpp
u8 padding[2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:36

