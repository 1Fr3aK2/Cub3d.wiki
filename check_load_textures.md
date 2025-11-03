# 📝 check_load_textures

Checks whether all required textures and color values are loaded in the map structure.

## ⚙️ Parameters

| Parameter | Type     | Description |
|-----------|----------|-------------|
| `map`     | `t_map *` | Pointer to the map structure containing texture paths and color information. Must be non-NULL. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `true`       | All required textures (`north`, `south`, `east`, `west`) and color values (`ceiling`, `floor`) are present. |
| `false`      | The `map` pointer is NULL, or one or more textures or color values are missing. |

## 📖 Description

The `check_load_textures` function verifies that a given `t_map` structure has all the necessary resources loaded for rendering the map:

1. Checks if the `map` pointer is NULL; if so, returns `false`.  
2. Checks that all four wall textures (`north`, `south`, `east`, `west`) are present; if any are missing, returns `false`.  
3. Checks that both `ceiling` and `floor` color values are set; if either is missing, returns `false`.  
4. If all checks pass, returns `true`.  

> Note: This function does **not** perform any memory allocation or file validation; it only checks for non-NULL pointers in the structure.

## 💡 Example Usage

```c
t_map map;
bool result;

// Assume map is initialized elsewhere
result = check_load_textures(&map);
if (!result)
{
    printf("Error: missing textures or color values.\n");
}
else
{
    printf("All textures and colors loaded successfully.\n");
}
