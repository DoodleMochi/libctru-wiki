{#lightsemaphore}

# LightSemaphore

```cpp
#include <synchronization.h>
```

```cpp
struct LightSemaphore
```

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:26

A light semaphore.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`s32`](api.md#s32) | [`current_count`](#current_count)  | The current release count of the semaphore. |
| [`s16`](api.md#s16) | [`num_threads_acq`](#num_threads_acq)  | Number of threads concurrently acquiring the semaphore. |
| [`s16`](api.md#s16) | [`max_count`](#max_count)  | The maximum release count of the semaphore. |

---

{#current_count}

### current_count

```cpp
s32 current_count
```

Type: [`s32`](api.md#s32)

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:28

The current release count of the semaphore.

---

{#num_threads_acq}

### num_threads_acq

```cpp
s16 num_threads_acq
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:29

Number of threads concurrently acquiring the semaphore.

---

{#max_count}

### max_count

```cpp
s16 max_count
```

Type: [`s16`](api.md#s16)

Defined in C:/devkitPro/libctru/include/3ds/synchronization.h:30

The maximum release count of the semaphore.

