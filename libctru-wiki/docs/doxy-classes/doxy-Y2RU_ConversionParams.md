{#y2ru_conversionparams}

# Y2RU_ConversionParams

```cpp
#include <y2r.h>
```

```cpp
struct Y2RU_ConversionParams
```

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:99

Structure used to configure all parameters at once.

You can send a batch of configuration parameters using this structure and [Y2RU_SetConversionParams](api.md#y2ru_setconversionparams).

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`Y2RU_InputFormat`](api.md#y2ru_inputformat) | [`input_format`](#input_format)  | Value passed to [Y2RU_SetInputFormat](api.md#y2ru_setinputformat). |
| [`Y2RU_OutputFormat`](api.md#y2ru_outputformat) | [`output_format`](#output_format)  | Value passed to [Y2RU_SetOutputFormat](api.md#y2ru_setoutputformat). |
| [`Y2RU_Rotation`](api.md#y2ru_rotation) | [`rotation`](#rotation-2)  | Value passed to [Y2RU_SetRotation](api.md#y2ru_setrotation). |
| [`Y2RU_BlockAlignment`](api.md#y2ru_blockalignment) | [`block_alignment`](#block_alignment)  | Value passed to [Y2RU_SetBlockAlignment](api.md#y2ru_setblockalignment). |
| [`s16`](api.md#s16) | [`input_line_width`](#input_line_width)  | Value passed to [Y2RU_SetInputLineWidth](api.md#y2ru_setinputlinewidth). |
| [`s16`](api.md#s16) | [`input_lines`](#input_lines)  | Value passed to [Y2RU_SetInputLines](api.md#y2ru_setinputlines). |
| [`Y2RU_StandardCoefficient`](api.md#y2ru_standardcoefficient) | [`standard_coefficient`](#standard_coefficient)  | Value passed to [Y2RU_SetStandardCoefficient](api.md#y2ru_setstandardcoefficient). |
| [`u8`](api.md#u8) | [`unused`](#unused)  | Unused. |
| [`u16`](api.md#u16) | [`alpha`](#alpha)  | Value passed to [Y2RU_SetAlpha](api.md#y2ru_setalpha). |

---

{#input_format}

### input_format

```cpp
Y2RU_InputFormat input_format
```

Type: [`Y2RU_InputFormat`](api.md#y2ru_inputformat)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:101

Value passed to [Y2RU_SetInputFormat](api.md#y2ru_setinputformat).

---

{#output_format}

### output_format

```cpp
Y2RU_OutputFormat output_format
```

Type: [`Y2RU_OutputFormat`](api.md#y2ru_outputformat)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:102

Value passed to [Y2RU_SetOutputFormat](api.md#y2ru_setoutputformat).

---

{#rotation-2}

### rotation

```cpp
Y2RU_Rotation rotation
```

Type: [`Y2RU_Rotation`](api.md#y2ru_rotation)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:103

Value passed to [Y2RU_SetRotation](api.md#y2ru_setrotation).

---

{#block_alignment}

### block_alignment

```cpp
Y2RU_BlockAlignment block_alignment
```

Type: [`Y2RU_BlockAlignment`](api.md#y2ru_blockalignment)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:104

Value passed to [Y2RU_SetBlockAlignment](api.md#y2ru_setblockalignment).

---

{#input_line_width}

### input_line_width

```cpp
s16 input_line_width
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:105

Value passed to [Y2RU_SetInputLineWidth](api.md#y2ru_setinputlinewidth).

---

{#input_lines}

### input_lines

```cpp
s16 input_lines
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:106

Value passed to [Y2RU_SetInputLines](api.md#y2ru_setinputlines).

---

{#standard_coefficient}

### standard_coefficient

```cpp
Y2RU_StandardCoefficient standard_coefficient
```

Type: [`Y2RU_StandardCoefficient`](api.md#y2ru_standardcoefficient)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:107

Value passed to [Y2RU_SetStandardCoefficient](api.md#y2ru_setstandardcoefficient).

---

{#unused}

### unused

```cpp
u8 unused
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:108

Unused.

---

{#alpha}

### alpha

```cpp
u16 alpha
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/services/y2r.h:109

Value passed to [Y2RU_SetAlpha](api.md#y2ru_setalpha).

