# 📝 set_player_direction

Sets the player's viewing direction and camera plane based on the starting direction character ('N', 'S', 'E', or 'W').

## ⚙️ Parameters

| Parameter | Type | Description |
|------------|------|-------------|
| `player` | `t_player*` | Pointer to the player structure to be updated. |
| `dir` | `char` | The direction character representing the player's facing direction (`'N'`, `'S'`, `'E'`, or `'W'`). |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value; it directly updates the player’s direction and plane vectors. |

## 📖 Description

The `set_player_direction` function configures the player's **direction vector** (`dir_x`, `dir_y`) and the **camera plane vector** (`plane_x`, `plane_y`) according to the starting direction provided in the map.

These vectors define both the direction the player is facing and the camera's projection plane, which is essential for rendering the 3D scene in a raycasting engine.

- `'N'` → Facing north (up)  
- `'S'` → Facing south (down)  
- `'E'` → Facing east (right)  
- `'W'` → Facing west (left)  

Each direction sets both the direction and camera plane vectors appropriately to match the correct orientation in the game world.

## 💡 Example Usage

```c
t_player player;
set_player_direction(&player, 'E'); // Sets the player to face East

printf("dir_x: %.2f, dir_y: %.2f\n", player.dir_x, player.dir_y);
printf("plane_x: %.2f, plane_y: %.2f\n", player.plane_x, player.plane_y);
