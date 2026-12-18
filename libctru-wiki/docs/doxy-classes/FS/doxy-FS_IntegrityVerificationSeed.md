{#fs_integrityverificationseed}

# FS_IntegrityVerificationSeed

```cpp
#include <fs.h>
```

```cpp
struct FS_IntegrityVerificationSeed
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:198

Integrity verification seed.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u8`](../api.md#u8) | [`aesCbcMac`](#aescbcmac)  | AES-CBC MAC over a SHA256 hash, which hashes the first 0x110-bytes of the cleartext SEED. |
| [`u8`](../api.md#u8) | [`movableSed`](#movablesed)  | The "nand/private/movable.sed", encrypted with AES-CTR using the above MAC for the counter. |

---

{#aescbcmac}

### aesCbcMac

```cpp
u8 aesCbcMac[0x10]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:200

AES-CBC MAC over a SHA256 hash, which hashes the first 0x110-bytes of the cleartext SEED.

---

{#movablesed}

### movableSed

```cpp
u8 movableSed[0x120]
```

Defined in C:/devkitPro/libctru/include/3ds/services/fs.h:201

The "nand/private/movable.sed", encrypted with AES-CTR using the above MAC for the counter.

