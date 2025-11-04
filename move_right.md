# 📝 move_right

Moves the player to the right relative to their current facing direction, while checking for wall collisions to prevent moving into solid objects.

## ⚙️ Parameters

| Parameter | Type    | Description |
|------------|---------|-------------|
| `data`     | `t_data*` | Pointer to the main game data structure containing player and map information. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value. |

## 📖 Description

The `move_right` function updates the player’s position to simulate a right strafe movement.  
The movement is performed perpendicular to the player’s facing direction (`dir_x`, `dir_y`), at a fixed speed defined by `MOVE_SPEED`.

The function performs collision detection before updating the player’s position:
- It first calculates potential new coordinates (`new_x`, `new_y`) by moving along the perpendicular direction.
- It checks each axis separately with the [`is_wall`](https://github.com/1Fr3aK2/Cub3d/wiki/is_wall)`()` function to ensure the new position does not collide with a wall.
- If the new position is valid (no wall detected), it updates the player’s coordinates accordingly.

If the `data` pointer is `NULL`, the function returns immediately and performs no operation.

## 💡 Example Usage

```c
// Example usage of move_right within a game loop
if (key_pressed(KEY_D))  // Assuming 'D' is the strafe-right key
    move_right(&game_data);
