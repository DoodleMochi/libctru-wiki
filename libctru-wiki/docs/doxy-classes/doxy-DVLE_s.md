{#dvle_s}

# DVLE_s

```cpp
#include <shbin.h>
```

```cpp
struct DVLE_s
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:74

DVLE data.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`DVLE_type`](api.md#dvle_type) | [`type`](#type-1)  | DVLE type. |
| `bool` | [`mergeOutmaps`](#mergeoutmaps)  | true = merge vertex/geometry shader outmaps ('dummy' output attribute is present). |
| [`DVLE_geoShaderMode`](api.md#dvle_geoshadermode) | [`gshMode`](#gshmode)  | Geometry shader operation mode. |
| [`u8`](api.md#u8) | [`gshFixedVtxStart`](#gshfixedvtxstart)  | Starting float uniform register number for storing the fixed-size primitive vertex array. |
| [`u8`](api.md#u8) | [`gshVariableVtxNum`](#gshvariablevtxnum)  | Number of fully-defined vertices in the variable-size primitive vertex array. |
| [`u8`](api.md#u8) | [`gshFixedVtxNum`](#gshfixedvtxnum)  | Number of vertices in the fixed-size primitive vertex array. |
| [`DVLP_s`](doxy-DVLP_s.md#dvlp_s) * | [`dvlp`](#dvlp-1)  | Contained DVLPs. |
| [`u32`](api.md#u32) | [`mainOffset`](#mainoffset)  | Offset of the start of the main function. |
| [`u32`](api.md#u32) | [`endmainOffset`](#endmainoffset)  | Offset of the end of the main function. |
| [`u32`](api.md#u32) | [`constTableSize`](#consttablesize)  | Constant table size. |
| [`DVLE_constEntry_s`](doxy-DVLE_constEntry_s.md#dvle_constentry_s) * | [`constTableData`](#consttabledata)  | Constant table data. |
| [`u32`](api.md#u32) | [`outTableSize`](#outtablesize)  | Output table size. |
| [`DVLE_outEntry_s`](doxy-DVLE_outEntry_s.md#dvle_outentry_s) * | [`outTableData`](#outtabledata)  | Output table data. |
| [`u32`](api.md#u32) | [`uniformTableSize`](#uniformtablesize)  | Uniform table size. |
| [`DVLE_uniformEntry_s`](doxy-DVLE_uniformEntry_s.md#dvle_uniformentry_s) * | [`uniformTableData`](#uniformtabledata)  | Uniform table data. |
| `char *` | [`symbolTableData`](#symboltabledata)  | Symbol table data. |
| [`u8`](api.md#u8) | [`outmapMask`](#outmapmask)  | Output map mask. |
| [`u32`](api.md#u32) | [`outmapData`](#outmapdata)  | Output map data. |
| [`u32`](api.md#u32) | [`outmapMode`](#outmapmode)  | Output map mode. |
| [`u32`](api.md#u32) | [`outmapClock`](#outmapclock)  | Output map attribute clock. |

---

{#type-1}

### type

```cpp
DVLE_type type
```

Type: [`DVLE_type`](api.md#dvle_type)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:75

DVLE type.

---

{#mergeoutmaps}

### mergeOutmaps

```cpp
bool mergeOutmaps
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:76

true = merge vertex/geometry shader outmaps ('dummy' output attribute is present).

---

{#gshmode}

### gshMode

```cpp
DVLE_geoShaderMode gshMode
```

Type: [`DVLE_geoShaderMode`](api.md#dvle_geoshadermode)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:77

Geometry shader operation mode.

---

{#gshfixedvtxstart}

### gshFixedVtxStart

```cpp
u8 gshFixedVtxStart
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:78

Starting float uniform register number for storing the fixed-size primitive vertex array.

---

{#gshvariablevtxnum}

### gshVariableVtxNum

```cpp
u8 gshVariableVtxNum
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:79

Number of fully-defined vertices in the variable-size primitive vertex array.

---

{#gshfixedvtxnum}

### gshFixedVtxNum

```cpp
u8 gshFixedVtxNum
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:80

Number of vertices in the fixed-size primitive vertex array.

---

{#dvlp-1}

### dvlp

```cpp
DVLP_s * dvlp
```

Type: [`DVLP_s`](doxy-DVLP_s.md#dvlp_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:81

Contained DVLPs.

---

{#mainoffset}

### mainOffset

```cpp
u32 mainOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:82

Offset of the start of the main function.

---

{#endmainoffset}

### endmainOffset

```cpp
u32 endmainOffset
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:83

Offset of the end of the main function.

---

{#consttablesize}

### constTableSize

```cpp
u32 constTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:84

Constant table size.

---

{#consttabledata}

### constTableData

```cpp
DVLE_constEntry_s * constTableData
```

Type: [`DVLE_constEntry_s`](doxy-DVLE_constEntry_s.md#dvle_constentry_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:85

Constant table data.

---

{#outtablesize}

### outTableSize

```cpp
u32 outTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:86

Output table size.

---

{#outtabledata}

### outTableData

```cpp
DVLE_outEntry_s * outTableData
```

Type: [`DVLE_outEntry_s`](doxy-DVLE_outEntry_s.md#dvle_outentry_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:87

Output table data.

---

{#uniformtablesize}

### uniformTableSize

```cpp
u32 uniformTableSize
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:88

Uniform table size.

---

{#uniformtabledata}

### uniformTableData

```cpp
DVLE_uniformEntry_s * uniformTableData
```

Type: [`DVLE_uniformEntry_s`](doxy-DVLE_uniformEntry_s.md#dvle_uniformentry_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:89

Uniform table data.

---

{#symboltabledata}

### symbolTableData

```cpp
char * symbolTableData
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:90

Symbol table data.

---

{#outmapmask}

### outmapMask

```cpp
u8 outmapMask
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:91

Output map mask.

---

{#outmapdata}

### outmapData

```cpp
u32 outmapData[8]
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:92

Output map data.

---

{#outmapmode}

### outmapMode

```cpp
u32 outmapMode
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:93

Output map mode.

---

{#outmapclock}

### outmapClock

```cpp
u32 outmapClock
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shbin.h:94

Output map attribute clock.

