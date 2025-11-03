# 📝 alloc_map

This function allocates memory for a map structure, filling it with data from a buffer. It copies each line from the buffer into the newly allocated memory for the map.

## ⚙️ Parameters

| Parameter | Type       | Description                                                        |
|-----------|------------|--------------------------------------------------------------------|
| `map`     | `t_map*`   | A pointer to the map structure, which will hold the allocated map. |
| `i`       | `int*`     | A pointer to an integer that keeps track of the current position in the buffer. |

## 🔁 Returns

| Return value | Description                                              |
|--------------|----------------------------------------------------------|
| `bool`       | Returns `true` if memory allocation and copying were successful, `false` otherwise. |

## 📖 Description

The `alloc_map` function allocates memory for a map structure by copying the contents of the `buffer` field into a newly allocated array of strings. It processes the buffer starting from the index specified by the value pointed to by `i`. The function performs the following steps:

- First, it checks if the `map`, `map->buffer`, or `i` are `NULL`, or if the value pointed to by `i` is negative. If any of these conditions are met, the function returns `false`.
- The function allocates memory for `map->map` using `ft_calloc`, where the size is determined by the number of lines in the `map->buffer` minus the value of `i`, plus one for the null terminator.
- It then loops through the buffer starting at the position indicated by `i`, copying each line into `map->map` using `ft_strdup`.
- If memory allocation fails during the copying process, it prints an error message, frees the already allocated lines using [`free_arr`](https://github.com/1Fr3aK2/Cub3d/wiki/free_arr), and returns `false`.
- After successfully copying all lines, it frees the original `map->buffer` and sets it to `NULL`.
- Finally, if everything completes without errors, the function returns `true`.

## 💡 Example Usage

```c
t_map map = {0}; // Initialize the map structure
int index = 0;   // The index of the buffer from where to start copying

if (alloc_map(&map, &index)) {
    printf("Map allocated successfully!\n");
} else {
    printf("Error allocating the map.\n");
}
