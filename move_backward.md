# 📝 move_backward

Moves the player backward, opposite to the direction they are currently facing, based on their directional vector and movement speed.

## ⚙️ Parameters

| Parameter | Type     | Description                                                        |
|-----------|----------|--------------------------------------------------------------------|
| `data`    | `t_data*`| Pointer to the main game data structure containing the player and map information. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `void`       | This function does not return a value. |

## 📖 Description

The `move_backward` function updates the player's position to move them backward, opposite to the direction they are currently facing. It calculates new potential coordinates based on the player's direction vector (`dir_x`, `dir_y`) and a constant movement speed (`MOVE_SPEED`).

Before updating the player's position, the function checks for collisions using the [`is_wall`](https://github.com/1Fr3aK2/Cub3d/wiki/is_wall) function to ensure that the new position does not intersect a wall.  
If there is no wall in the intended direction of movement, the player’s `x` and `y` coordinates are updated accordingly.

- The function first ensures that the `data` pointer is valid.
- The new potential position is calculated as:
  - `new_x = player.x + player.dir_x * MOVE_SPEED`
  - `new_y = player.y + player.dir_y * MOVE_SPEED`
- Each axis (`x` and `y`) is checked independently to allow smooth sliding along walls.
- This function moves the player backward, which is the opposite movement of `move_forward`.

## 💡 Example Usage

```c
t_data data; // Game data structure containing the map and player info
// Assume data.player.dir_x and data.player.dir_y are set to the direction the player is facing

move_backward(&data); // Moves the player backward if no wall is behind
