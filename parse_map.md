# 📝 parse_map

Parses the map data from the buffer, loads textures, and sets up the map structure for the program.

## ⚙️ Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `data` | `t_data *` | Pointer to the main data structure containing the map buffer and map structure. Must be non-NULL. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `true` | Map parsed successfully, textures loaded, and map structure initialized. |
| `false` | Parsing failed due to invalid data pointer, missing textures, or map setup error. Function calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error) with the relevant error message. |

## 📖 Description

The `parse_map` function performs the following steps:

1. Checks if the `data` pointer is valid. If not, calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error) and returns `false`.
2. Iterates over the map buffer lines until all textures are loaded using [`check_load_textures`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error).
   - If a buffer line is `NULL`, triggers an error via [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error).
   - Skips empty lines.
   - Processes non-empty lines to set textures using [`set_texture`](https://github.com/1Fr3aK2/Cub3d/wiki/set_texture) after replacing tabs.
   - If texture setup fails, calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error).
3. After loading textures, sets up the actual map structure using [`set_map`](https://github.com/1Fr3aK2/Cub3d/wiki/set_map). If this fails, calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error) and returns `false`.
4. Calculates and stores the map height using [`ft_stralen`](https://github.com/1Fr3aK2/Cub3d/wiki/ft_stralen).
5. Returns `true` on successful parsing and map setup.

## 💡 Example Usage

```c
t_data data;

// Assume data.map.buffer is already populated with map lines
if (!parse_map(&data))
{
    printf("Failed to parse map.\n");
    return 1;
}

// data.map is now initialized with textures and map structure ready
