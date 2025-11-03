# 📝 get_map

Loads the map from a file into memory, performing all necessary validation and parsing.

## ⚙️ Parameters

| Parameter    | Type       | Description |
|--------------|------------|-------------|
| `file_name`  | `char *`   | Path to the map file to be loaded. Must be a valid string. |
| `data`       | `t_data *` | Pointer to the main data structure where map and file information will be stored. Must be non-NULL and have a valid `map.height`. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `void`       | The function does not return. If any error occurs (invalid pointer, file cannot be opened, memory allocation failure, or parsing error), it calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)() and terminates the program. |

## 📖 Description

The `get_map` function performs the following steps:

1. Validates input parameters (`file_name` and `data`) and ensures that `data->map.height > 0`.  
2. Opens the file in read-only mode. If the file cannot be opened, it calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()`.  
3. Allocates memory for `data->map.buffer` to store the map lines. If allocation fails, it calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()`.  
4. Calls [`start_buffer`](https://github.com/1Fr3aK2/Cub3d/wiki/start_buffer)`(data)` to initialize the buffer.  
5. Calls [`alloc_buffer`](https://github.com/1Fr3aK2/Cub3d/wiki/alloc_buffer)`(data, &i)` to populate the buffer; if it fails, calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()`.  
6. Calls [`parse_map`](https://github.com/1Fr3aK2/Cub3d/wiki/parse_map)`(data)` to parse the loaded map; if parsing fails, calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()`.  
7. Closes the file descriptor after successfully loading and parsing the map.  

This function ensures that the map is fully loaded into memory, properly allocated, and correctly parsed before use by other parts of the program.

## 💡 Example Usage

```c
t_data data;
data.map.height = 10; // Example: previously determined map height

get_map("map.cub", &data);

// At this point, data.map.buffer contains the loaded map lines
