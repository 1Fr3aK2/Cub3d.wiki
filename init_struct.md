# 📝 init_struct

Initializes a `t_data` structure by setting all its bytes to zero. This ensures that all fields are in a clean state before being used.

## ⚙️ Parameters

| Parameter | Type     | Description                                      |
|-----------|----------|--------------------------------------------------|
| `data`    | `t_data *` | Pointer to the structure to initialize. Must be non-NULL. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `void`       | The function does not return a value.          |

## 📖 Description

The `init_struct` function performs the following:

1. Checks if the `data` pointer is `NULL`. If it is, the function simply returns without performing any operation.  
2. Uses `ft_bzero` to zero out all bytes of the `t_data` structure. This is equivalent to setting all numeric fields to `0` and all pointers to `NULL`, ensuring a clean initialization state.  

This function is typically called **before any other operation that populates or manipulates the `t_data` structure**, to prevent undefined behavior caused by uninitialized memory.

## 💡 Example Usage

```c
t_data data;

init_struct(&data);

// Now all fields of `data` are zeroed and safe to use
