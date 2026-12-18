{#nim_titleprogress}

# NIM_TitleProgress

```cpp
#include <nim.h>
```

```cpp
struct NIM_TitleProgress
```

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:56

Output struct for NIM downloads/installations in progress.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`u32`](api.md#u32) | [`state`](#state-3)  | State, see [NIM_DownloadState](api.md#nim_downloadstate) enum. |
| [`Result`](api.md#result-1) | [`lastResult`](#lastresult)  | Last result code in NIM. |
| [`u64`](api.md#u64) | [`downloadedSize`](#downloadedsize)  | Amount of bytes that have been downloaded. |
| [`u64`](api.md#u64) | [`totalSize`](#totalsize)  | Amount of bytes that need to be downloaded in total. |

---

{#state-3}

### state

```cpp
u32 state
```

Type: [`u32`](api.md#u32)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:58

State, see [NIM_DownloadState](api.md#nim_downloadstate) enum.

---

{#lastresult}

### lastResult

```cpp
Result lastResult
```

Type: [`Result`](api.md#result-1)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:59

Last result code in NIM.

---

{#downloadedsize}

### downloadedSize

```cpp
u64 downloadedSize
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:60

Amount of bytes that have been downloaded.

---

{#totalsize}

### totalSize

```cpp
u64 totalSize
```

Type: [`u64`](api.md#u64)

Defined in C:/devkitPro/libctru/include/3ds/services/nim.h:61

Amount of bytes that need to be downloaded in total.

