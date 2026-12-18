{#socu_dnstableentry}

# SOCU_DNSTableEntry

```cpp
#include <soc.h>
```

```cpp
struct SOCU_DNSTableEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:91

One entry of the DNS servers table retrieved by using [SOCU_GetNetworkOpt](api.md#socu_getnetworkopt) and [NETOPT_DNS_TABLE](api.md#networkopt).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`family`](#family)  |  |
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`ip`](#ip-2)  | Family of the address of the DNS server. |
| [`u8`](api.md#u8) | [`padding`](#padding-11)  | IP of the DNS server. |

---

{#family}

### family

```cpp
u32 family
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:93

---

{#ip-2}

### ip

```cpp
struct in_addr ip
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:94

Family of the address of the DNS server.

---

{#padding-11}

### padding

```cpp
u8 padding[12]
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:95

IP of the DNS server.

