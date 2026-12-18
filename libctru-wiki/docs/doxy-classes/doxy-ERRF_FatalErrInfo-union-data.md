{#uniondata}

# [union].data

```cpp
union [union].data
```

Defined in C:/devkitPro/libctru/include/3ds/errf.h:52

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| [`ERRF_ExceptionData`](doxy-ERRF_ExceptionData.md#errf_exceptiondata) | [`exception_data`](#exception_data)  | Data for when type is ERRF_ERRTYPE_EXCEPTION. |
| `char` | [`failure_mesg`](#failure_mesg)  | String for when type is ERRF_ERRTYPE_FAILURE. |

---

{#exception_data}

### exception_data

```cpp
ERRF_ExceptionData exception_data
```

Type: [`ERRF_ExceptionData`](doxy-ERRF_ExceptionData.md#errf_exceptiondata)

Defined in C:/devkitPro/libctru/include/3ds/errf.h:53

Data for when type is ERRF_ERRTYPE_EXCEPTION.

---

{#failure_mesg}

### failure_mesg

```cpp
char failure_mesg[0x60]
```

Defined in C:/devkitPro/libctru/include/3ds/errf.h:54

String for when type is ERRF_ERRTYPE_FAILURE.

