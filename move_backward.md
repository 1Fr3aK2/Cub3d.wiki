# 📝 move_backward

Moves the player backward based on their current direction and position, while checking for wall collisions.

## ⚙️ Parameters

| Parameter | Type     | Description |
|------------|----------|-------------|
| `data`     | `t_data*` | Pointer to the main game data structure containing the player and map information. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value. |

## 📖 Description

The `move_backward` function updates the player's position to move them backward relative to their current direction. The movement is based on the player's direction vectors (`dir_x`, `dir_y`) and the constant `MOVE_SPEED`.

Before updating the position, the function checks for collisions using the [`is_wall`](https://github.com/1Fr3aK2/Cub3d/wiki/is_wall) function to ensure the player does not move into walls.

### Function logic:
1. Calculates tentative new coordinates (`new_x`, `new_y`) by moving the player backward along their direction vector.
2. Checks if the new position along the X-axis or Y-axis collides with a wall.
3. Updates the player’s position only if the movement does not result in a collision.

If `data` is `NULL`, the function returns immediately without performing any operations.

## 💡 Example Usage

```c
t_data data;

// Initialize player and map before use
data.player.x = 10.0;
data.player.y = 5.0;
data.player.dir_x = 1.0;
data.player.dir_y = 0.0;

// Move the player backward
move_backward(&data);

printf("Player position: (%f, %f)\n", data.player.x, data.player.y);
