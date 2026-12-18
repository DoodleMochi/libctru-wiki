{#udsnetworkscaninfo}

# udsNetworkScanInfo

```cpp
#include <uds.h>
```

```cpp
struct udsNetworkScanInfo
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:134

Output structure generated from host scanning output.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`nwmBeaconDataReplyEntry`](../doxy-nwmBeaconDataReplyEntry.md#nwmbeacondatareplyentry) | [`datareply_entry`](#datareply_entry)  |  |
| [`udsNetworkStruct`](doxy-udsNetworkStruct.md#udsnetworkstruct) | [`network`](#network)  |  |
| [`udsNodeInfo`](doxy-udsNodeInfo.md#udsnodeinfo) | [`nodes`](#nodes)  |  |

---

{#datareply_entry}

### datareply_entry

```cpp
nwmBeaconDataReplyEntry datareply_entry
```

Type: [`nwmBeaconDataReplyEntry`](../doxy-nwmBeaconDataReplyEntry.md#nwmbeacondatareplyentry)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:135

---

{#network}

### network

```cpp
udsNetworkStruct network
```

Type: [`udsNetworkStruct`](doxy-udsNetworkStruct.md#udsnetworkstruct)

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:136

---

{#nodes}

### nodes

```cpp
udsNodeInfo nodes[UDS_MAXNODES]
```

Defined in C:/devkitPro/libctru/include/3ds/services/uds.h:137

