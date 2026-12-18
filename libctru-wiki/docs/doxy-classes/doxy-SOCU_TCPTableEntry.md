{#socu_tcptableentry}

# SOCU_TCPTableEntry

```cpp
#include <soc.h>
```

```cpp
struct SOCU_TCPTableEntry
```

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:83

One entry of the TCP sockets table retrieved by using [SOCU_GetNetworkOpt](api.md#socu_getnetworkopt) and [NETOPT_TCP_TABLE](api.md#networkopt).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`state`](#state-4)  | **See also**: TCP states defines |
| struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage) | [`local`](#local)  | Local address information. |
| struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage) | [`remote`](#remote)  | Remote address information. |

---

{#state-4}

### state

```cpp
u32 state
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:85

**See also**: TCP states defines

---

{#local}

### local

```cpp
struct sockaddr_storage local
```

Type: struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:86

Local address information.

---

{#remote}

### remote

```cpp
struct sockaddr_storage remote
```

Type: struct [`sockaddr_storage`](doxy-sockaddr_storage.md#sockaddr_storage)

Defined in C:/devkitPro/libctru/include/3ds/services/soc.h:87

Remote address information.

