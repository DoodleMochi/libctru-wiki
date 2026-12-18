{#c3d_light_t}

# C3D_Light_t

```cpp
struct C3D_Light_t
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:124

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u16`](../api.md#u16) | [`flags`](#flags-4)  |  |
| [`u16`](../api.md#u16) | [`id`](#id)  |  |
| `C3D_LightEnv *` | [`parent`](#parent-2)  |  |
| [`C3D_LightLut`](doxy-C3D_LightLut.md#c3d_lightlut) * | [`lut_SP`](#lut_sp)  |  |
| [`C3D_LightLut`](doxy-C3D_LightLut.md#c3d_lightlut) * | [`lut_DA`](#lut_da)  |  |
| `float` | [`ambient`](#ambient)  |  |
| `float` | [`diffuse`](#diffuse)  |  |
| `float` | [`specular0`](#specular0)  |  |
| `float` | [`specular1`](#specular1)  |  |
| [`C3D_LightConf`](doxy-C3D_LightConf.md#c3d_lightconf) | [`conf`](#conf)  |  |

---

{#flags-4}

### flags

```cpp
u16 flags
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/c3d/light.h:126

---

{#id}

### id

```cpp
u16 id
```

Type: [`u16`](../api.md#u16)

Defined in C:/devkitPro/libctru/include/c3d/light.h:126

---

{#parent-2}

### parent

```cpp
C3D_LightEnv * parent
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:127

---

{#lut_sp}

### lut_SP

```cpp
C3D_LightLut * lut_SP
```

Type: [`C3D_LightLut`](doxy-C3D_LightLut.md#c3d_lightlut) *

Defined in C:/devkitPro/libctru/include/c3d/light.h:128

---

{#lut_da}

### lut_DA

```cpp
C3D_LightLut * lut_DA
```

Type: [`C3D_LightLut`](doxy-C3D_LightLut.md#c3d_lightlut) *

Defined in C:/devkitPro/libctru/include/c3d/light.h:128

---

{#ambient}

### ambient

```cpp
float ambient[3]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:129

---

{#diffuse}

### diffuse

```cpp
float diffuse[3]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:130

---

{#specular0}

### specular0

```cpp
float specular0[3]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:131

---

{#specular1}

### specular1

```cpp
float specular1[3]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:132

---

{#conf}

### conf

```cpp
C3D_LightConf conf
```

Type: [`C3D_LightConf`](doxy-C3D_LightConf.md#c3d_lightconf)

Defined in C:/devkitPro/libctru/include/c3d/light.h:133

