# 📝 check_player

This function checks if there is exactly one player character in the map and validates the characters in the map.

## ⚙️ Parameters

| Parameter | Type     | Description                                                   |
|-----------|----------|---------------------------------------------------------------|
| `map`     | `t_map*` | A pointer to the map structure containing the game map data. |

## 🔁 Returns

| Return value | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| `bool`       | Returns `true` if exactly one player is present and all characters are valid, otherwise `false`. |

## 📖 Description

The `check_player` function verifies that a game map contains exactly one player character and only valid characters. 

- First, it checks if the `map` pointer is `NULL`. If so, it returns `false`.
- It then calls [`check_valid_chars`](https://github.com/1Fr3aK2/Cub3d/wiki/check_valid_chars)`(map)` to ensure that all characters in the map are valid. If invalid characters are found, it returns `false`.
- The function iterates through each cell of the 2D map array, counting occurrences of player characters defined in the `PLAYER` array.
- If more than one player character is found, the function immediately returns `false`.
- After scanning the entire map, if no player character is found, it also returns `false`.
- Only if exactly one player character exists and all characters are valid, the function returns `true`.

## 💡 Example Usage

```c
t_map map = load_map("map.txt"); // Assume load_map loads the map into the t_map structure

if (check_player(&map)) {
    printf("Map has exactly one player and is valid.\n");
} else {
    printf("Map is invalid or has incorrect number of players.\n");
}
