# 🗂️ Structures Overview

This section defines constants and structures used throughout the Cub3D project for representing the 2D map, player data, textures, graphics management via MiniLibX (MLX), and overall game state.

---

## ⚙️ Constants

| Constant | Type | Description |
|----------|------|-------------|
| `WIN_W` | `int` | The width of the game window in pixels (default: **1024**). |
| `WIN_H` | `int` | The height of the game window in pixels (default: **768**). |
| `VALID_CHARS` | `char*` | String containing all valid map characters: walls (`'1'`), empty spaces (`'0'`), player orientations (`'N'`, `'S'`, `'E'`, `'W'`), and spaces. |
| `WALL` | `char` | Character representing a wall (`'1'`). |
| `SPACE` | `char` | Character representing an empty floor tile (`'0'`). |
| `ORIENTATION` | `char*` | String of all possible player orientations (`"NSEW"`). |
| `NORTH` | `char` | Character representing the north orientation (`'N'`). |
| `SOUTH` | `char` | Character representing the south orientation (`'S'`). |
| `WEST` | `char` | Character representing the west orientation (`'W'`). |
| `EAST` | `char` | Character representing the east orientation (`'E'`). |
| `PLAYER` | `char*` | String containing all possible player direction identifiers (`"NSWE"`). |

---

## 🧩 Structures

### 🗃️ t_file

This structure stores information about an open file used to read the map data.

| Field | Type | Description |
|-------|------|-------------|
| `fd`  | `int` | File descriptor used to read the map or configuration file. |

---

### 🖼️ t_img

Represents an MLX image object, which can be used as a rendering surface or texture.

| Field | Type | Description |
|-------|------|-------------|
| `img` | `void*` | Pointer to the MLX image object. |
| `width` | `int` | Width of the image in pixels. |
| `height` | `int` | Height of the image in pixels. |

---

### 🪟 t_mlx

Contains references to the MiniLibX (MLX) environment, including the window and image currently being displayed.

| Field | Type | Description |
|-------|------|-------------|
| `mlx` | `void*` | Pointer to the MLX instance used for managing the graphical environment. |
| `win` | `void*` | Pointer to the MLX window object where the game is rendered. |
| `img` | `t_img` | Embedded image structure used for drawing frames. |

---

### 🗺️ t_map

Holds the game’s map data, including textures and the 2D layout representation.

| Field | Type | Description |
|-------|------|-------------|
| `buffer`   | `char**` | Temporary buffer holding raw map lines read from the file. |
| `map`      | `char**` | The final, validated 2D map representation. |
| `temp_map` | `char**` | Temporary map used during validation or processing. |
| `north`    | `char*`  | File path to the north wall texture. |
| `south`    | `char*`  | File path to the south wall texture. |
| `west`     | `char*`  | File path to the west wall texture. |
| `east`     | `char*`  | File path to the east wall texture. |
| `floor`    | `char*`  | File path to the floor texture. |
| `ceiling`  | `char*`  | File path to the ceiling texture. |
| `height`   | `int`    | Number of rows (height) of the map. |

---

### 🎮 t_player

Stores the player's position, movement direction, and camera plane used for raycasting and rendering.

| Field | Type | Description |
|-------|------|-------------|
| `x` | `double` | Player’s horizontal position on the map (center of the tile). |
| `y` | `double` | Player’s vertical position on the map (center of the tile). |
| `dir_x` | `double` | X component of the direction vector (indicates where the player is facing). |
| `dir_y` | `double` | Y component of the direction vector. |
| `plane_x` | `double` | X component of the camera plane, defining the player’s field of view. |
| `plane_y` | `double` | Y component of the camera plane, defining the player’s field of view. |

This structure is essential for handling player movement, orientation, and rendering the 3D scene using raycasting.

---

### 🧱 t_data

Main structure that aggregates all game components (MLX system, player, map, and file management) into a single container.

| Field | Type | Description |
|-------|------|-------------|
| `img` | `t_img` | Image buffer used for rendering. |
| `mlx` | `t_mlx` | MLX environment containing the window and image data. |
| `player` | `t_player` | Player data including position and direction. |
| `map` | `t_map` | Map data including layout and texture paths. |
| `file` | `t_file` | File structure used for managing the map file descriptor. |

This structure simplifies memory management and function calls by centralizing all essential subsystems into one unified structure.

---

## 📖 Description

These constants and structures form the backbone of the **Cub3D engine**, handling input data, rendering, and game logic:

- `VALID_CHARS` defines which characters are accepted in map files.  
- `t_file` manages file descriptors for reading configuration and map files.  
- `t_img`, `t_mlx`, and `t_data` handle all **MiniLibX** graphics operations.  
- `t_map` stores both raw and processed map data along with texture paths.  
- `t_player` defines the player’s position, direction, and camera plane for rendering 3D perspectives.  

Together, these structures enable efficient management of the game's world, player state, and graphical output.

---

## 💡 Example Usage

```c
t_file file;
file.fd = open("maps/map.cub", O_RDONLY);

t_map map = {0};
map.north = map.south = map.west = map.east = NULL;

t_player player = {0};
player.x = 5.5;
player.y = 3.5;
player.dir_x = 0;
player.dir_y = -1;
player.plane_x = 0.66;
player.plane_y = 0;

t_mlx mlx = {0};
mlx.mlx = mlx_init();
mlx.win = mlx_new_window(mlx.mlx, WIN_W, WIN_H, "Cub3D");

t_data data = {0};
data.file = file;
data.map = map;
data.player = player;
data.mlx = mlx;

printf("Player position: (%.2f, %.2f)\n", data.player.x, data.player.y);
