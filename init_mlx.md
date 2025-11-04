# 📝 init_mlx

Initializes the MiniLibX (MLX) graphics system for the game.  
This function sets up the connection with MLX, creates the game window, and initializes an image buffer for rendering.

## ⚙️ Parameters

| Parameter | Type | Description |
|------------|------|-------------|
| `data` | `t_data*` | Pointer to the main game data structure that holds all MLX-related objects. |

## 🔁 Returns

| Return value | Description |
|---------------|-------------|
| `void` | This function does not return a value. It modifies the `data` structure directly. |

## 📖 Description

The `init_mlx` function prepares the graphical environment using the MiniLibX library.  
It performs the following steps in order:

1. Verifies that the `data` pointer is not `NULL`.  
2. Initializes the connection with MLX using `mlx_init()`.  
3. Creates a new window with predefined dimensions (`WIN_W`, `WIN_H`) and the title `"Cub3d"`.  
4. Creates a new image buffer where all rendering will be drawn before being displayed in the window.  
5. If any of these steps fail, it calls [`exit_error`](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)`()` to safely terminate the program and display an appropriate error message.

## ⚠️ Error Handling

- If the MLX connection fails, the program exits with the message: `"Error creating the connection with mlx"`.
- If the window creation fails, it exits with: `"Error creating the window with mlx"`.
- If the image creation fails, it exits with: `"Error creating the image with mlx"`.

## 💡 Example Usage

```c
t_data data;

init_mlx(&data);

// At this point, data.mlx.mlx, data.mlx.win, and data.mlx.img.img are ready to use.
