# 📝 set_player_direction

Sets the player's facing direction and corresponding camera plane based on the given starting direction character (`'N'`, `'S'`, `'E'`, or `'W'`).

## ⚙️ Parameters

| Parameter | Type | Description |
|------------|------|-------------|
| `player` | `t_player*` | Pointer to the player structure whose direction will be initialized. |
| `dir` | `char` | Character representing the player's starting direction (`'N'`, `'S'`, `'E'`, or `'W'`). |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value; it updates the player's direction and camera plane internally. |

## 📖 Description

The `set_player_direction` function determines the player's initial **view direction** and **camera plane orientation** depending on the given direction character.  
It calls the helper function [`set_directions`](https://github.com/1Fr3aK2/Cub3d/wiki/set_directions)`()` with parameters that define the player's direction vector (`dir_x`, `dir_y`) and the camera plane (`plane_x`, `plane_y`).

The orientation is set as follows:

- `'N'` → Player faces **north** (upwards).  
  - Direction: `(0, -1)`  
  - Plane: `(0.66, 0)`  
- `'S'` → Player faces **south** (downwards).  
  - Direction: `(0, 1)`  
  - Plane: `(-0.66, 0)`  
- `'E'` → Player faces **east** (right).  
  - Direction: `(1, 0)`  
  - Plane: `(0, 0)`  
- `'W'` → Player faces **west** (left).  
  - Direction: `(-1, 0)`  
  - Plane: `(0, 0)`  

This setup is essential for raycasting-based rendering, as it defines how the world is projected onto the screen from the player's perspective.

## 💡 Example Usage

```c
t_player player;

// Set player facing north
set_player_direction(&player, 'N');

printf("Player Direction: (%.2f, %.2f)\n", player.dir_x, player.dir_y);
printf("Camera Plane: (%.2f, %.2f)\n", player.plane_x, player.plane_y);
