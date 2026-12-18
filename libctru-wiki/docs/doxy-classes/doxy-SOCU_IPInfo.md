{#socu_ipinfo}

# SOCU_IPInfo

```cpp
#include <soc.h>
```

```cpp
struct SOCU_IPInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:40

Structure returned by [SOCU_GetNetworkOpt](api.md#socu_getnetworkopt) when using [NETOPT_IP_INFO](api.md#networkopt).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`ip`](#ip)  | Current IPv4 address. |
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`netmask`](#netmask)  | Current network mask. |
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`broadcast`](#broadcast)  | Current network broadcast address. |

---

{#ip}

### ip

```cpp
struct in_addr ip
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:42

Current IPv4 address.

---

{#netmask}

### netmask

```cpp
struct in_addr netmask
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:43

Current network mask.

---

{#broadcast}

### broadcast

```cpp
struct in_addr broadcast
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:44

Current network broadcast address.

