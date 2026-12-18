{#shaderinstance_s}

# shaderInstance_s

```cpp
#include <shaderProgram.h>
```

```cpp
struct shaderInstance_s
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:18

Describes an instance of either a vertex or geometry shader.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`DVLE_s`](doxy-DVLE_s.md#dvle_s) * | [`dvle`](#dvle-1)  | Shader DVLE. |
| [`u16`](api.md#u16) | [`boolUniforms`](#booluniforms)  | Boolean uniforms. |
| [`u16`](api.md#u16) | [`boolUniformMask`](#booluniformmask)  | Used boolean uniform mask. |
| [`u32`](api.md#u32) | [`intUniforms`](#intuniforms)  | Integer uniforms. |
| [`float24Uniform_s`](doxy-float24Uniform_s.md#float24uniform_s) * | [`float24Uniforms`](#float24uniforms)  | 24-bit float uniforms. |
| [`u8`](api.md#u8) | [`intUniformMask`](#intuniformmask)  | Used integer uniform mask. |
| [`u8`](api.md#u8) | [`numFloat24Uniforms`](#numfloat24uniforms)  | Float uniform count. |

---

{#dvle-1}

### dvle

```cpp
DVLE_s * dvle
```

Type: [`DVLE_s`](doxy-DVLE_s.md#dvle_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:20

Shader DVLE.

---

{#booluniforms}

### boolUniforms

```cpp
u16 boolUniforms
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:21

Boolean uniforms.

---

{#booluniformmask}

### boolUniformMask

```cpp
u16 boolUniformMask
```

Type: [`u16`](api.md#u16)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:22

Used boolean uniform mask.

---

{#intuniforms}

### intUniforms

```cpp
u32 intUniforms[4]
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:23

Integer uniforms.

---

{#float24uniforms}

### float24Uniforms

```cpp
float24Uniform_s * float24Uniforms
```

Type: [`float24Uniform_s`](doxy-float24Uniform_s.md#float24uniform_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:24

24-bit float uniforms.

---

{#intuniformmask}

### intUniformMask

```cpp
u8 intUniformMask
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:25

Used integer uniform mask.

---

{#numfloat24uniforms}

### numFloat24Uniforms

```cpp
u8 numFloat24Uniforms
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:26

Float uniform count.

