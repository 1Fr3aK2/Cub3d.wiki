# 📝 init_player

Initializes the player's position and direction based on the map data.  
The function searches the map for the player's starting point, defined by one of the direction characters (`'N'`, `'S'`, `'E'`, `'W'`), and sets the player's coordinates and facing direction accordingly.

## ⚙️ Parameters

| Parameter | Type     | Description |
|------------|----------|-------------|
| `data` | `t_data *` | Pointer to the main game data structure containing the map and player information. Must be properly initialized before calling this function. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value. It directly modifies the `player` and `map` fields within the `data` structure. |

## 📖 Description

The `init_player` function iterates through the 2D array `data->map.map` to locate the player’s initial position and orientation.  

When it encounters one of the direction characters:
- `'N'` → Player faces north  
- `'S'` → Player faces south  
- `'E'` → Player faces east  
- `'W'` → Player faces west  

The function then:

1. Sets the player's coordinates (`player.x` and `player.y`) to the center of the corresponding tile (`x + 0.5`, `y + 0.5`).  
2. Calls [`set_player_direction`]()`(https://github.com/1Fr3aK2/Cub3d/wiki/set_player_direction)` to initialize the player’s direction vector.  
3. Replaces the map character with `'0'`, marking that cell as walkable ground.  
4. Exits the loop immediately once the player is initialized.  

If the function finishes scanning the entire map without finding a starting position, it prints an error message —  
`"ERROR:\nplayer not found in map"` — to standard error and terminates the program using `exit(1)`.

## 💡 Example Usage

```c
t_data data;

// Assume data.map.map is already loaded with level data
init_player(&data);

printf("Player initialized at position (%.2f, %.2f)\n", data.player.x, data.player.y);
