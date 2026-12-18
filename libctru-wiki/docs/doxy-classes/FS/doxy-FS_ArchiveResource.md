{#fs_archiveresource}

# FS_ArchiveResource

```cpp
#include <fs.h>
```

```cpp
struct FS_ArchiveResource
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:173

Archive resource information.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`sectorSize`](#sectorsize)  | Size of each sector, in bytes. |
| [`u32`](../api.md#u32) | [`clusterSize`](#clustersize)  | Size of each cluster, in bytes. |
| [`u32`](../api.md#u32) | [`totalClusters`](#totalclusters)  | Total number of clusters. |
| [`u32`](../api.md#u32) | [`freeClusters`](#freeclusters)  | Number of free clusters. |

---

{#sectorsize}

### sectorSize

```cpp
u32 sectorSize
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:175

Size of each sector, in bytes.

---

{#clustersize}

### clusterSize

```cpp
u32 clusterSize
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:176

Size of each cluster, in bytes.

---

{#totalclusters}

### totalClusters

```cpp
u32 totalClusters
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:177

Total number of clusters.

---

{#freeclusters}

### freeClusters

```cpp
u32 freeClusters
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:178

Number of free clusters.

