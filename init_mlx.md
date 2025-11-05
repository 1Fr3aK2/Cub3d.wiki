# 📝 init_mlx

Initializes the MiniLibX (MLX) graphics system for the game.  
This function sets up the connection with MLX, creates the game window, initializes an image buffer for rendering, and sets up essential event hooks.

## ⚙️ Parameters

| Parameter | Type | Description |
|------------|------|-------------|
| `data` | `t_data*` | Pointer to the main game data structure that holds all MLX-related objects. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value. It modifies the `data` structure directly. |

## 📖 Description

The `init_mlx` function prepares the graphical environment using the MiniLibX (MLX) library.  
It performs several initialization steps required for setting up the game window and rendering system.

### Initialization Steps

1. **Validate the input pointer:**  
   Ensures that the `data` pointer is not `NULL`. If it is, the function returns immediately.

2. **Initialize MLX connection:**  
   Calls `mlx_init()` to establish a connection with the X server or graphics subsystem.  
   If this fails, the function calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`(data, "Error creating the connection with mlx")`.

3. **Create the game window:**  
   Uses `mlx_new_window()` to create a new window with predefined dimensions (`WIN_W`, `WIN_H`) and the title `"Cub3d"`.  
   If the window cannot be created, the program exits with an appropriate error message.

4. **Create an image buffer:**  
   Calls `mlx_new_image()` to allocate a new image that serves as the main rendering buffer.  
   If the image creation fails, the program exits via [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error).

5. **Set up event hooks:**  
   Registers event handlers using `mlx_hook()`:
   - `KeyPress`: Calls [`handle_keypress`](https://github.com/1Fr3aK2/Cub3d/wiki/handle_keypress)`()` when a key is pressed.
   - `DestroyNotify`: Calls [`press_x`](https://github.com/1Fr3aK2/Cub3d/wiki/press_x)`()` when the user closes the window.

These hooks ensure proper input handling and allow the program to respond to window-close events safely.

## ⚠️ Error Handling

| Error Condition | Behavior |
|-----------------|-----------|
| MLX connection fails | Calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`(data, "Error creating the connection with mlx")` |
| Window creation fails | Calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`(data, "Error creating the window with mlx")` |
| Image creation fails | Calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`(data, "Error creating the image with mlx")` |

All errors are handled immediately to prevent undefined behavior or memory leaks.

## 💡 Example Usage

```c
t_data data;

init_mlx(&data);

// After this call, the following are properly initialized:
// - data.mlx.mlx: MLX connection
// - data.mlx.win: Game window
// - data.mlx.img.img: Image buffer for rendering
// Event hooks are also active for key input and window closing.
