# 📝 check_textures

This function verifies that all textures and color values in a map structure are valid.

## ⚙️ Parameters

| Parameter | Type     | Description                                          |
|-----------|----------|------------------------------------------------------|
| `map`     | `t_map*` | A pointer to the map structure containing textures and color values. |

## 🔁 Returns

| Return value | Description                                                |
|--------------|------------------------------------------------------------|
| `bool`       | Returns `true` if all textures and color values are valid, otherwise returns `false`. |

## 📖 Description

The `check_textures` function checks whether all textures and color values in a map are valid:

- It uses the [`verify_texture`](https://github.com/1Fr3aK2/Cub3d/wiki/verify_texture) function to check that each wall texture (`east`, `north`, `south`, `west`) is correctly loaded or accessible.
- It uses the [`check_rgb`](https://github.com/1Fr3aK2/Cub3d/wiki/check_rgb) function to validate the ceiling and floor color values.
- If any texture or color is invalid, the function immediately returns `false`.
- If all checks pass, the function returns `true`.

This function ensures that the map is fully configured with valid textures and colors before further processing.

## 💡 Example Usage

```c
t_map map = {0};
// Assume map textures and colors are initialized elsewhere

if (check_textures(&map)) {
    printf("All textures and colors are valid.\n");
} else {
    printf("Some textures or colors are invalid.\n");
}
