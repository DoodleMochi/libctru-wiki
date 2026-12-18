{#pxidev_spibuffer}

# PXIDEV_SPIBuffer

```cpp
#include <pxidev.h>
```

```cpp
struct PXIDEV_SPIBuffer
```

Defined in C:/devkitPro/libctru/include/3ds/services/pxidev.h:25

Card SPI transfer buffer.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `void *` | [`ptr`](#ptr)  | Data pointer. |
| [`u32`](api.md#u32) | [`size`](#size-11)  | Data size. |
| [`u8`](api.md#u8) | [`transferOption`](#transferoption)  | Transfer options. See pxiDevMakeTransferOption. |
| [`u64`](api.md#u64) | [`waitOperation`](#waitoperation)  | Wait operation. See pxiDevMakeWaitOperation. |

---

{#ptr}

### ptr

```cpp
void * ptr
```

Defined in C:/devkitPro/libctru/include/3ds/services/pxidev.h:26

Data pointer.

---

{#size-11}

### size

```cpp
u32 size
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/pxidev.h:27

Data size.

---

{#transferoption}

### transferOption

```cpp
u8 transferOption
```

Type: [`u8`](api.md#u8)

Defined in C:/devkitPro/libctru/include/3ds/services/pxidev.h:28

Transfer options. See pxiDevMakeTransferOption.

---

{#waitoperation}

### waitOperation

```cpp
u64 waitOperation
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/pxidev.h:29

Wait operation. See pxiDevMakeWaitOperation.

