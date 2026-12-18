{#mvdstd_config}

# MVDSTD_Config

```cpp
#include <mvd.h>
```

```cpp
struct MVDSTD_Config
```

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:66

Processing configuration.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`MVDSTD_InputFormat`](../api.md#mvdstd_inputformat) | [`input_type`](#input_type)  | Input type. |
| [`u32`](../api.md#u32) | [`unk_x04`](#unk_x04)  | Unknown. |
| [`u32`](../api.md#u32) | [`unk_x08`](#unk_x08)  | Unknown. Referred to as "H264 range" in SKATER. |
| [`u32`](../api.md#u32) | [`inwidth`](#inwidth)  | Input width. |
| [`u32`](../api.md#u32) | [`inheight`](#inheight)  | Input height. |
| [`u32`](../api.md#u32) | [`physaddr_colorconv_indata`](#physaddr_colorconv_indata)  | Physical address of color conversion input data. |
| [`u32`](../api.md#u32) | [`physaddr_colorconv_unk0`](#physaddr_colorconv_unk0)  | Physical address used with color conversion. |
| [`u32`](../api.md#u32) | [`physaddr_colorconv_unk1`](#physaddr_colorconv_unk1)  | Physical address used with color conversion. |
| [`u32`](../api.md#u32) | [`physaddr_colorconv_unk2`](#physaddr_colorconv_unk2)  | Physical address used with color conversion. |
| [`u32`](../api.md#u32) | [`physaddr_colorconv_unk3`](#physaddr_colorconv_unk3)  | Physical address used with color conversion. |
| [`u32`](../api.md#u32) | [`unk_x28`](#unk_x28)  | Unknown. |
| [`u32`](../api.md#u32) | [`enable_cropping`](#enable_cropping)  | Enables cropping with the input image when non-zero via the following 4 words. |
| [`u32`](../api.md#u32) | [`input_crop_x_pos`](#input_crop_x_pos)  |  |
| [`u32`](../api.md#u32) | [`input_crop_y_pos`](#input_crop_y_pos)  |  |
| [`u32`](../api.md#u32) | [`input_crop_height`](#input_crop_height)  |  |
| [`u32`](../api.md#u32) | [`input_crop_width`](#input_crop_width)  |  |
| [`u32`](../api.md#u32) | [`unk_x54`](#unk_x54)  | Unknown. |
| [`MVDSTD_OutputFormat`](../api.md#mvdstd_outputformat) | [`output_type`](#output_type)  | Output type. |
| [`u32`](../api.md#u32) | [`outwidth`](#outwidth)  | Output width. |
| [`u32`](../api.md#u32) | [`outheight`](#outheight)  | Output height. |
| [`u32`](../api.md#u32) | [`physaddr_outdata0`](#physaddr_outdata0)  | Physical address of output data. |
| [`u32`](../api.md#u32) | [`physaddr_outdata1`](#physaddr_outdata1)  | Additional physical address for output data, only used when the output format type is value 0x00020001. |
| [`u32`](../api.md#u32) | [`unk_x6c`](#unk_x6c)  | Unknown. |
| [`u32`](../api.md#u32) | [`flag_x104`](#flag_x104)  | This enables using the following 4 words when non-zero. |
| [`u32`](../api.md#u32) | [`output_x_pos`](#output_x_pos)  | Output X position in the output buffer. |
| [`u32`](../api.md#u32) | [`output_y_pos`](#output_y_pos)  | Same as above except for the Y pos. |
| [`u32`](../api.md#u32) | [`output_width_override`](#output_width_override)  | Used for aligning the output width when larger than the output width. Overrides the output width when smaller than the output width. |
| [`u32`](../api.md#u32) | [`output_height_override`](#output_height_override)  | Same as output_width_override except for the output height. |
| [`u32`](../api.md#u32) | [`unk_x118`](#unk_x118)  |  |

---

{#input_type}

### input_type

```cpp
MVDSTD_InputFormat input_type
```

Type: [`MVDSTD_InputFormat`](../api.md#mvdstd_inputformat)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:67

Input type.

---

{#unk_x04}

### unk_x04

```cpp
u32 unk_x04
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:68

Unknown.

---

{#unk_x08}

### unk_x08

```cpp
u32 unk_x08
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:69

Unknown. Referred to as "H264 range" in SKATER.

---

{#inwidth}

### inwidth

```cpp
u32 inwidth
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:70

Input width.

---

{#inheight}

### inheight

```cpp
u32 inheight
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:71

Input height.

---

{#physaddr_colorconv_indata}

### physaddr_colorconv_indata

```cpp
u32 physaddr_colorconv_indata
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:72

Physical address of color conversion input data.

---

{#physaddr_colorconv_unk0}

### physaddr_colorconv_unk0

```cpp
u32 physaddr_colorconv_unk0
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:73

Physical address used with color conversion.

---

{#physaddr_colorconv_unk1}

### physaddr_colorconv_unk1

```cpp
u32 physaddr_colorconv_unk1
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:74

Physical address used with color conversion.

---

{#physaddr_colorconv_unk2}

### physaddr_colorconv_unk2

```cpp
u32 physaddr_colorconv_unk2
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:75

Physical address used with color conversion.

---

{#physaddr_colorconv_unk3}

### physaddr_colorconv_unk3

```cpp
u32 physaddr_colorconv_unk3
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:76

Physical address used with color conversion.

---

{#unk_x28}

### unk_x28

```cpp
u32 unk_x28[0x18 > >2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:77

Unknown.

---

{#enable_cropping}

### enable_cropping

```cpp
u32 enable_cropping
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:78

Enables cropping with the input image when non-zero via the following 4 words.

---

{#input_crop_x_pos}

### input_crop_x_pos

```cpp
u32 input_crop_x_pos
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:79

---

{#input_crop_y_pos}

### input_crop_y_pos

```cpp
u32 input_crop_y_pos
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:80

---

{#input_crop_height}

### input_crop_height

```cpp
u32 input_crop_height
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:81

---

{#input_crop_width}

### input_crop_width

```cpp
u32 input_crop_width
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:82

---

{#unk_x54}

### unk_x54

```cpp
u32 unk_x54
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:83

Unknown.

---

{#output_type}

### output_type

```cpp
MVDSTD_OutputFormat output_type
```

Type: [`MVDSTD_OutputFormat`](../api.md#mvdstd_outputformat)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:84

Output type.

---

{#outwidth}

### outwidth

```cpp
u32 outwidth
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:85

Output width.

---

{#outheight}

### outheight

```cpp
u32 outheight
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:86

Output height.

---

{#physaddr_outdata0}

### physaddr_outdata0

```cpp
u32 physaddr_outdata0
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:87

Physical address of output data.

---

{#physaddr_outdata1}

### physaddr_outdata1

```cpp
u32 physaddr_outdata1
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:88

Additional physical address for output data, only used when the output format type is value 0x00020001.

---

{#unk_x6c}

### unk_x6c

```cpp
u32 unk_x6c[0x98 > >2]
```

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:89

Unknown.

---

{#flag_x104}

### flag_x104

```cpp
u32 flag_x104
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:90

This enables using the following 4 words when non-zero.

---

{#output_x_pos}

### output_x_pos

```cpp
u32 output_x_pos
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:91

Output X position in the output buffer.

---

{#output_y_pos}

### output_y_pos

```cpp
u32 output_y_pos
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:92

Same as above except for the Y pos.

---

{#output_width_override}

### output_width_override

```cpp
u32 output_width_override
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:93

Used for aligning the output width when larger than the output width. Overrides the output width when smaller than the output width.

---

{#output_height_override}

### output_height_override

```cpp
u32 output_height_override
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:94

Same as output_width_override except for the output height.

---

{#unk_x118}

### unk_x118

```cpp
u32 unk_x118
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/mvd.h:95

