# 📝 check_load_textures

Checks whether all required textures and color values are properly loaded and assigned before rendering.

---

## ⚙️ Parameters

| Parameter  | Type      | Description |
|-------------|-----------|-------------|
| `floor`     | `char *`  | Pointer to the string containing floor color data. Must not be `NULL`. |
| `ceiling`   | `char *`  | Pointer to the string containing ceiling color data. Must not be `NULL`. |
| `map`       | `t_map *` | Pointer to the map structure containing texture paths. Must not be `NULL`. |

---

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `true`        | All texture and color pointers are valid (non-NULL). |
| `false`       | One or more required pointers are `NULL` (missing texture or color data). |

---

## 📖 Description

The `check_load_textures` function ensures that the provided `t_map` structure and color values are correctly initialized before starting the rendering process.

It performs a series of validation checks:

1. Verifies that the pointers `map`, `floor`, and `ceiling` are not `NULL`.  
2. Checks that all texture paths (`north`, `south`, `east`, `west`) in the `map` structure are set.  
3. Confirms that both color parameters (`ceiling` and `floor`) are valid.  
4. Returns `true` only if all validations pass successfully.

> ⚠️ **Note:**  
> This function does not perform file or memory validation.  
> It only checks for pointer validity to ensure required resources have been loaded.

---

## 💡 Example Usage

```c
t_map *map;
bool result;

map = init_map(); // Assume initialization done elsewhere

result = check_load_textures(map->floor, map->ceiling, map);
if (!result)
{
    printf("Error: Missing textures or color data.\n");
}
else
{
    printf("All textures and color values are correctly loaded.\n");
}
