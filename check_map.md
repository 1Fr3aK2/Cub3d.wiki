# 📝 check_map

This function validates the map structure by performing several checks, including character validation, player presence, memory allocation, map boundaries, and texture configuration.

## ⚙️ Parameters

| Parameter | Type     | Description                                 |
|-----------|----------|---------------------------------------------|
| `map`     | `t_map*` | A pointer to the map structure to be checked. |

## 🔁 Returns

| Return value | Description                                                   |
|--------------|---------------------------------------------------------------|
| `bool`       | Returns `true` if all checks pass and the map is valid, or `false` if any check fails. |

## 📖 Description

The `check_map` function performs a series of validations on the given map structure:

1. Checks if the map pointer is `NULL`.
2. Calls [`check_valid_chars`]() to ensure all characters in the map are valid.
3. Calls [`check_player`]() to ensure there is exactly one player defined on the map.
4. Calls [`alloc_temp_map`]() to allocate temporary memory for map processing.
5. Calls [`check_surroundings`]() to ensure the map boundaries are valid and closed.
6. Calls [`check_textures`]() to ensure all required textures are correctly configured.

If any of these checks fail, the function returns `false`. If all checks pass successfully, it returns `true`.

- The function acts as a high-level validator that orchestrates multiple lower-level checks for map integrity.
- It ensures both memory safety and game logic correctness before the map is used.

## 💡 Example Usage

```c
t_map map; 
// Assume map has been initialized and filled previously

if (check_map(&map)) {
    printf("Map is valid and ready to use.\n");
} else {
    printf("Map validation failed.\n");
}
