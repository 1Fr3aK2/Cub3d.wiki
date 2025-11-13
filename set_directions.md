# 📝 set_directions

Initializes and sets the player's direction and camera plane values inside the global game data structure.

## ⚙️ Parameters

| Parameter | Type | Description |
|------------|------|-------------|
| `dir_x` | `float` | The x-component of the player’s viewing direction vector. |
| `dir_y` | `float` | The y-component of the player’s viewing direction vector. |
| `plane_x` | `float` | The x-component of the camera plane vector used for the raycasting projection. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value; it directly updates the player structure inside the global data. |

## 📖 Description

The `set_directions` function creates a temporary `t_player` structure and assigns it the provided direction (`dir_x`, `dir_y`) and camera plane (`plane_x`) values.  
After initializing these values, it updates the global game state by storing this configured player in the [`data_s`](https://github.com/1Fr3aK2/Cub3d/wiki/data_s)`()` singleton structure.

This function is typically called during the initialization phase of the game to set up the player's orientation and projection parameters before rendering begins.

- The **direction vector** (`dir_x`, `dir_y`) determines where the player is facing.  
- The **camera plane vector** (`plane_x`) defines the horizontal projection plane for the raycasting algorithm.  

Both are crucial for accurate rendering of the 3D scene based on the player's viewpoint.

## 💡 Example Usage

```c
// Set the player's initial direction and camera plane
set_directions(1.0f, 0.0f, 0.66f);

// The global player now has these direction values set
printf("Player direction: (%.2f, %.2f)\n", data_s()->player.dir_x, data_s()->player.dir_y);
printf("Camera plane X: %.2f\n", data_s()->player.plane_x);
