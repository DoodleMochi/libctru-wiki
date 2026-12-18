{#socu_routingtableentry}

# SOCU_RoutingTableEntry

```cpp
#include <soc.h>
```

```cpp
struct SOCU_RoutingTableEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:54

One entry of the routing table retrieved by using [SOCU_GetNetworkOpt](api.md#socu_getnetworkopt) and [NETOPT_ROUTING_TABLE](api.md#networkopt).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`dest_ip`](#dest_ip)  | Destination IP address of the route. |
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`netmask`](#netmask-1)  | Mask used for this route. |
| struct [`in_addr`](doxy-in_addr.md#in_addr) | [`gateway`](#gateway)  | Gateway address to reach the network. |
| [`u32`](api.md#u32) | [`flags`](#flags-12)  | Linux netstat flags. |
| [`u64`](api.md#u64) | [`time`](#time-1)  | number of milliseconds since 1st Jan 1900 00:00. |

---

{#dest_ip}

### dest_ip

```cpp
struct in_addr dest_ip
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:56

Destination IP address of the route.

---

{#netmask-1}

### netmask

```cpp
struct in_addr netmask
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:57

Mask used for this route.

---

{#gateway}

### gateway

```cpp
struct in_addr gateway
```

Type: struct [`in_addr`](doxy-in_addr.md#in_addr)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:58

Gateway address to reach the network.

---

{#flags-12}

### flags

```cpp
u32 flags
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:59

Linux netstat flags.

**See also**: [ROUTING_FLAG_G](api.md#routing_flag_g)

---

{#time-1}

### time

```cpp
u64 time
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:60

number of milliseconds since 1st Jan 1900 00:00.

