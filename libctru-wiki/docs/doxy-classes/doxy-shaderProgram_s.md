{#shaderprogram_s}

# shaderProgram_s

```cpp
#include <shaderProgram.h>
```

```cpp
struct shaderProgram_s
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:30

Describes an instance of a full shader program.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`shaderInstance_s`](doxy-shaderInstance_s.md#shaderinstance_s) * | [`vertexShader`](#vertexshader)  | Vertex shader. |
| [`shaderInstance_s`](doxy-shaderInstance_s.md#shaderinstance_s) * | [`geometryShader`](#geometryshader)  | Geometry shader. |
| [`u32`](api.md#u32) | [`geoShaderInputPermutation`](#geoshaderinputpermutation)  | Geometry shader input permutation. |
| [`u8`](api.md#u8) | [`geoShaderInputStride`](#geoshaderinputstride)  | Geometry shader input stride. |

---

{#vertexshader}

### vertexShader

```cpp
shaderInstance_s * vertexShader
```

Type: [`shaderInstance_s`](doxy-shaderInstance_s.md#shaderinstance_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:32

Vertex shader.

---

{#geometryshader}

### geometryShader

```cpp
shaderInstance_s * geometryShader
```

Type: [`shaderInstance_s`](doxy-shaderInstance_s.md#shaderinstance_s) *

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:33

Geometry shader.

---

{#geoshaderinputpermutation}

### geoShaderInputPermutation

```cpp
u32 geoShaderInputPermutation[2]
```

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:34

Geometry shader input permutation.

---

{#geoshaderinputstride}

### geoShaderInputStride

```cpp
u8 geoShaderInputStride
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/gpu/shaderProgram.h:35

Geometry shader input stride.

