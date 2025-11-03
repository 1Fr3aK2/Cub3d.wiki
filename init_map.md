# 📝 init_map

Initializes the map by loading it from a file, parsing its contents, and performing validation.

## ⚙️ Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `file` | `char *` | Path to the map file to be loaded. Must be a valid string ending with the correct map extension. |
| `data` | `t_data *` | Pointer to the main data structure where map and file information will be stored. Must be non-NULL. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `1` | Map successfully initialized. |
| `-1` | Invalid input parameters (`file` or `data` is NULL). |

> Note: If the map is invalid after parsing, the function will call `exit_error()` and terminate the program.

## 📖 Description

The `init_map` function performs the following steps:

1. Validates input parameters (`file` and `data`).  
2. Checks that the map file has the correct name and extension using [`check_map_name`](https://github.com/1Fr3aK2/Cub3d/wiki/check_map_name).  
3. Reads the lines of the file into memory with [`get_lines`](https://github.com/1Fr3aK2/Cub3d/wiki/get_lines).  
4. Loads and parses the map into the `data->map` structure via [`get_map`](https://github.com/1Fr3aK2/Cub3d/wiki/get_map).  
5. Validates the map structure using [`check_map`](https://github.com/1Fr3aK2/Cub3d/wiki/check_map). If validation fails, the program exits with an error message using [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error).  
6. Frees temporary resources allocated during parsing with [`free_all`](https://github.com/1Fr3aK2/Cub3d/wiki/free_all).  

## 💡 Example Usage

```c
t_data data;
int result;

result = init_map("map.cub", &data);
if (result == -1)
{
    printf("Error: invalid input parameters.\n");
}
