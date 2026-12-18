{#startupinfo}

# StartupInfo

```cpp
#include <svc.h>
```

```cpp
struct StartupInfo
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:516

Information for the main thread of a process.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `int` | [`priority`](#priority)  | Priority of the main thread. |
| [`u32`](api.md#u32) | [`stack_size`](#stack_size)  | Size of the stack of the main thread. |
| `int` | [`argc`](#argc)  | Unused on retail kernel. |
| [`u16`](api.md#u16) * | [`argv`](#argv)  | Unused on retail kernel. |
| [`u16`](api.md#u16) * | [`envp`](#envp)  | Unused on retail kernel. |

---

{#priority}

### priority

```cpp
int priority
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:518

Priority of the main thread.

---

{#stack_size}

### stack_size

```cpp
u32 stack_size
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/svc.h:519

Size of the stack of the main thread.

---

{#argc}

### argc

```cpp
int argc
```

Defined in C:/devkitPro/libctru/include/3ds/svc.h:520

Unused on retail kernel.

---

{#argv}

### argv

```cpp
u16 * argv
```

Type: [`u16`](api.md#u16) *

Defined in C:/devkitPro/libctru/include/3ds/svc.h:521

Unused on retail kernel.

---

{#envp}

### envp

```cpp
u16 * envp
```

Type: [`u16`](api.md#u16) *

Defined in C:/devkitPro/libctru/include/3ds/svc.h:522

Unused on retail kernel.

