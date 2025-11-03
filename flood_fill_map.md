# 📝 flood_fill_map

This function performs a flood fill algorithm on the map to check if the map is properly enclosed and valid. It recursively marks reachable positions and ensures there are no leaks to the outside of the map.

## ⚙️ Parameters

| Parameter | Type    | Description                                                       |
|-----------|---------|-------------------------------------------------------------------|
| `map`     | `t_map*`| A pointer to the map structure containing the map data and a temporary map for tracking visited positions. |
| `i`       | `int`   | The current row index in the map.                                 |
| `j`       | `int`   | The current column index in the map.                              |

## 🔁 Returns

| Return value | Description                                                |
|--------------|------------------------------------------------------------|
| `bool`       | Returns `true` if the flood fill successfully reaches only valid positions (the map is enclosed), `false` otherwise. |

## 📖 Description

The `flood_fill_map` function checks if a 2D map is fully enclosed using a recursive flood fill algorithm. It starts from a given position `(i, j)` and marks visited positions in a temporary map to avoid revisiting. The function considers the following rules:

- If the current position is out of bounds, points to a space character `' '`, or the map structure is `NULL`, it returns `false` (indicating a leak or invalid position).
- If the current position is a wall `'1'` or has already been visited, it returns `true`.
- Otherwise, it marks the current position as visited in `temp_map` and recursively calls itself in all four directions (up, down, left, right).
- If any recursive call returns `false`, the function propagates `false` up the recursion, indicating the map is invalid.

This function is typically used to validate that the map is properly surrounded by walls and there are no unintended gaps.

## 💡 Example Usage

```c
t_map map; 
// Assume map.map is a 2D array of chars representing the map
// and map.temp_map is a 2D array of bools initialized to false

if (flood_fill_map(&map, start_row, start_col)) {
    printf("Map is properly enclosed!\n");
} else {
    printf("Map is invalid or has leaks!\n");
}
