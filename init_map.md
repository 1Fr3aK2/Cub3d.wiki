# 📝 init_map

Initializes the game map by reading data from a file, validating its contents, and setting up essential map components such as player position and floor/ceiling colors.

## ⚙️ Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `file` | `char *` | Path to the map file to be loaded. Must be a valid string with the correct `.cub` extension. |
| `data` | `t_data *` | Pointer to the main data structure containing map, textures, and player information. Must not be `NULL`. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `1` | Map successfully initialized. |
| `-1` | Invalid input parameters (`file` or `data` is `NULL`). |

> ⚠️ **Note:** If the map fails validation or parsing, the function calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()` and terminates the program immediately.

## 📖 Description

The `init_map` function orchestrates the initialization of the map by sequentially validating, loading, parsing, and preparing the map for gameplay. It ensures that the map file is valid and that the map structure and player are correctly configured before proceeding.

### Step-by-step process:
1. **Parameter validation** – Checks if both `file` and `data` are non-NULL; otherwise, returns `-1`.  
2. **Filename validation** – Uses [`check_map_name`](https://github.com/1Fr3aK2/Cub3d/wiki/check_map_name) to ensure the provided file name has a valid `.cub` extension.  
3. **Read file contents** – Loads the file's lines into memory using [`get_lines`](https://github.com/1Fr3aK2/Cub3d/wiki/get_lines).  
4. **Parse map** – Extracts and processes map data into the `data->map` structure through [`get_map`](https://github.com/1Fr3aK2/Cub3d/wiki/get_map).  
5. **Validate map integrity** – Checks the correctness of the map layout via [`check_map`](https://github.com/1Fr3aK2/Cub3d/wiki/check_map). If the check fails, the function terminates with [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()`.  
6. **Set colors** – Converts floor and ceiling RGB values using [`set_fc_rgb`](https://github.com/1Fr3aK2/Cub3d/wiki/set_fc_rgb).  
7. **Initialize player** – Sets up the player’s starting position and orientation using [`init_player`](https://github.com/1Fr3aK2/Cub3d/wiki/init_player).  

Once all steps are successfully completed, the map is fully initialized and ready for rendering or game logic execution.

## 💡 Example Usage

```c
t_data data;
int result;

result = init_map("maps/level1.cub", &data);
if (result == -1)
{
    printf("Error: invalid input parameters.\n");
}
else
{
    printf("Map initialized successfully!\n");
}
