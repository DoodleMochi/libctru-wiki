{#socu_udptableentry}

# SOCU_UDPTableEntry

```cpp
#include <soc.h>
```

```cpp
struct SOCU_UDPTableEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:64

One entry of the UDP sockets table retrieved by using [SOCU_GetNetworkOpt](api.md#socu_getnetworkopt) and [NETOPT_UDP_TABLE](api.md#networkopt).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage) | [`local`](#local-1)  | Local address information. |
| struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage) | [`remote`](#remote-1)  | Remote address information. |

---

{#local-1}

### local

```cpp
struct sockaddr_storage local
```

Type: struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:66

Local address information.

---

{#remote-1}

### remote

```cpp
struct sockaddr_storage remote
```

Type: struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:67

Remote address information.

