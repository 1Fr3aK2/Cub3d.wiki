# 📝 set_directions

Initializes and sets the player's viewing direction and camera plane values inside a `t_player` structure.  
It also ensures the camera plane angle stays within the valid range of `[0, 2π]`.

---

## ⚙️ Parameters

| Parameter   | Type     | Description |
|-------------|----------|-------------|
| `dir_x`     | `float`  | The x-component of the player's direction vector. |
| `dir_y`     | `float`  | The y-component of the player's direction vector. |
| `plane_x`   | `float`  | The x-component of the camera plane angle used in raycasting. |
| `player`    | `t_player *` | Pointer to the player structure that will be updated. |

---

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `void`       | This function does not return a value; it directly modifies the fields of the provided `t_player` structure. |

---

## 📖 Description

The `set_directions` function assigns the player's direction vector (`dir_x`, `dir_y`) and the camera plane angle (`plane_x`) to the given `t_player` structure.

After setting these values, the function normalizes the `plane_x` angle so that it always stays inside the interval **0 ≤ plane_x ≤ 2π**.  
This prevents invalid camera orientation values that could cause incorrect raycasting behavior.

- The **direction vector** (`dir_x`, `dir_y`) specifies the direction the player is currently facing.  
- The **camera plane** (`plane_x`) represents the horizontal projection plane used for the raycasting system.  
- Keeping `plane_x` within `[0, 2π]` ensures consistent and predictable movement and rendering.

This function is typically used when initializing or updating the player's orientation.

---

## 💡 Example Usage

```c
t_player player;

// Initialize player's direction and camera plane
set_directions(1.0f, 0.0f, 7.0f, &player);

// After normalization, plane_x will be wrapped into the valid [0, 2π] range
printf("Direction: (%.2f, %.2f)\n", player.dir_x, player.dir_y);
printf("Plane X: %.2f\n", player.plane_x);
