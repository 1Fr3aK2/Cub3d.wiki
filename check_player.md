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

- First, it checks if the `map` pointer is `NULL` or if the map contains invalid characters via [`check_valid_chars`](https://github.com/1Fr3aK2/Cub3d/wiki/check_valid_chars)`. If either check fails, it returns `false`.
- It initializes a counter to track the number of player characters found.
- The function iterates through each row (`i`) and each column (`j`) of the 2D map array.
- For each cell, it calls [`is_player_char`](https://github.com/1Fr3aK2/Cub3d/wiki/is_player_char) to determine if the cell contains a player character.
- If a player character is found, the counter is incremented. If the counter exceeds 1, the function immediately returns `false`.
- After scanning the entire map, the function returns `true` only if exactly one player character exists.

## 💡 Example Usage

```c
t_map map = load_map("map.txt"); // Assume load_map loads the map into the t_map structure

if (check_player(&map)) {
    printf("Map has exactly one player and is valid.\n");
} else {
    printf("Map is invalid or has incorrect number of players.\n");
}
