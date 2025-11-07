# 📝 set_texture

This function sets the texture paths for the map, such as the images for the walls (north, south, west, east) and the floor and ceiling textures, based on a given input line.

## ⚙️ Parameters

| Parameter | Type   | Description                                                                 |
|-----------|--------|-----------------------------------------------------------------------------|
| `line`    | `char*`| The input line containing the texture key and the image file path.          |
| `map`     | `t_map*`| A pointer to the map structure that will store the configured textures.      |

## 🔁 Returns

| Return value | Description                                             |
|--------------|---------------------------------------------------------|
| `bool`       | Returns `true` if the textures were successfully configured, or `false` in case of an error. |

## 📖 Description

The `set_texture` function parses a given line of text to identify a key-value pair corresponding to a texture. The keys are defined as "NO" for north, "SO" for south, "WE" for west, "EA" for east, "C" for ceiling, and "F" for floor. The function checks whether the line is correctly formatted (with a key and a single file path), and whether the corresponding texture has already been set. If any issues are found, it returns `false` and frees any allocated memory. If the texture is successfully set, the function returns `true`.

- The function uses `ft_split` to split the input line into substrings separated by spaces.
- It checks for the presence and correctness of the key, then stores the texture path in the `map` structure, but only if that texture has not been set previously.
- If any errors occur during validation or memory allocation, the function frees the memory and returns `false`.

## 💡 Example Usage

```c
t_map map = {0}; // Initialize a map structure
char *line = "NO path/to/north/texture.png"; // Input line with the key and texture path

if (set_texture(line, &map)) {
    printf("Texture set successfully!\n");
} else {
    printf("Error setting texture.\n");
}
