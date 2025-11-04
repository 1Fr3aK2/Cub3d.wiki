# 📝 move_left

Moves the player to the left relative to their current facing direction, updating their position on the map if no walls block the movement.

## ⚙️ Parameters

| Parameter | Type     | Description |
|------------|----------|-------------|
| `data` | `t_data*` | Pointer to the main game data structure containing the player and map information. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value. |

## 📖 Description

The `move_left` function handles player movement to the left based on the player's current direction vector.  
It calculates the potential new `x` and `y` coordinates using the direction vector and a predefined movement speed (`MOVE_SPEED`), ensuring the player only moves if the destination position is not a wall.

### Function behavior:
1. Checks if the `data` pointer is valid.  
2. Computes the new tentative position by moving perpendicular to the player’s facing direction.  
   - The X coordinate decreases by `dir_x * MOVE_SPEED`.
   - The Y coordinate increases by `dir_x * MOVE_SPEED`.  
3. Calls [`is_wall`](https://github.com/1Fr3aK2/Cub3d/wiki/is_wall)`()` to verify if the new positions are walkable.
4. Updates the player's position (`x` and/or `y`) only if the new position does not collide with a wall.

This function ensures smooth side-step movement (strafe left) for the player, maintaining collision safety.

## 💡 Example Usage

```c
// Example: moving the player to the left during gameplay
if (key_pressed(KEY_A))
    move_left(&data);
