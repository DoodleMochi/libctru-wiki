{#c3d_lightenv_t}

# C3D_LightEnv_t

```cpp
struct C3D_LightEnv_t
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:52

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](../api.md#u32) | [`flags`](#flags-8)  |  |
| [`C3D_LightLut`](doxy-C3D_LightLut.md#c3d_lightlut) * | [`luts`](#luts)  |  |
| `float` | [`ambient`](#ambient-2)  |  |
| `C3D_Light *` | [`lights`](#lights)  |  |
| [`C3D_LightEnvConf`](doxy-C3D_LightEnvConf.md#c3d_lightenvconf) | [`conf`](#conf-1)  |  |
| [`C3D_Material`](doxy-C3D_Material.md#c3d_material) | [`material`](#material-1)  |  |

---

{#flags-8}

### flags

```cpp
u32 flags
```

Type: [`u32`](../api.md#u32)

Defined in C:/devkitPro/libctru/include/c3d/light.h:54

---

{#luts}

### luts

```cpp
C3D_LightLut * luts[6]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:55

---

{#ambient-2}

### ambient

```cpp
float ambient[3]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:56

---

{#lights}

### lights

```cpp
C3D_Light * lights[8]
```

Defined in C:/devkitPro/libctru/include/c3d/light.h:57

---

{#conf-1}

### conf

```cpp
C3D_LightEnvConf conf
```

Type: [`C3D_LightEnvConf`](doxy-C3D_LightEnvConf.md#c3d_lightenvconf)

Defined in C:/devkitPro/libctru/include/c3d/light.h:58

---

{#material-1}

### material

```cpp
C3D_Material material
```

Type: [`C3D_Material`](doxy-C3D_Material.md#c3d_material)

Defined in C:/devkitPro/libctru/include/c3d/light.h:59

