{#rbtree_node}

# rbtree_node

```cpp
#include <rbtree.h>
```

```cpp
struct rbtree_node
```

Defined in C:/devkitPro/libctru/include/3ds/util/rbtree.h:22

An rbtree node.

## Public Attributes

| Return | Name | Description |
|--------|------|-------------|
| `uintptr_t` | [`parent_color`](#parent_color)  | Parent color. |
| [`rbtree_node_t`](api.md#rbtree_node_t) * | [`child`](#child)  | Node children. |

---

{#parent_color}

### parent_color

```cpp
uintptr_t parent_color
```

Defined in C:/devkitPro/libctru/include/3ds/util/rbtree.h:24

Parent color.

---

{#child}

### child

```cpp
rbtree_node_t * child[2]
```

Defined in C:/devkitPro/libctru/include/3ds/util/rbtree.h:25

Node children.

