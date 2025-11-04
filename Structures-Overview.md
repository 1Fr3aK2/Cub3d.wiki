# 🗂️ Structures Overview

This section defines constants and structures used for representing a 2D map, its textures, the player’s position and direction, and general game data management.

## ⚙️ Constants

| Constant | Type | Description |
|----------|------|-------------|
| `VALID_CHARS` | `char*` | String containing all valid characters in the map: walls (`1`), spaces (`0`), and player orientations (`N`, `S`, `E`, `W`). |
| `WALL` | `char` | Character representing a wall (`'1'`). |
| `SPACE` | `char` | Character representing empty space (`'0'`). |
| `ORIENTATION` | `char*` | String containing all possible player orientations (`"NSEW"`). |
| `NORTH` | `char` | Character representing north orientation (`'N'`). |
| `SOUTH` | `char` | Character representing south orientation (`'S'`). |
| `WEST` | `char` | Character representing west orientation (`'W'`). |
| `EAST` | `char` | Character representing east orientation (`'E'`). |
| `PLAYER` | `char*` | String containing all player orientation characters (`"NSWE"`). |

## 🧩 Structures

### 🗃️ t_file

This structure is used to store file information, such as a file descriptor.

| Field | Type | Description |
|-------|------|-------------|
| `fd`  | `int` | File descriptor used for reading map files. |

---

### 🗺️ t_map

This structure represents the map and its associated textures.

| Field | Type | Description |
|-------|------|-------------|
| `buffer`   | `char**` | Temporary buffer storing the raw map lines read from the file. |
| `map`      | `char**` | The final map representation as a 2D array of characters. |
| `temp_map` | `char**` | Temporary map storage used during processing or validation. |
| `north`    | `char*`  | Path to the north wall texture. |
| `south`    | `char*`  | Path to the south wall texture. |
| `west`     | `char*`  | Path to the west wall texture. |
| `east`     | `char*`  | Path to the east wall texture. |
| `floor`    | `char*`  | Path to the floor texture. |
| `ceiling`  | `char*`  | Path to the ceiling texture. |
| `height`   | `int`    | Number of rows in the map. |

---

### 🎮 t_player

This structure stores the player's position, viewing direction, and camera plane used for rendering (raycasting).

| Field | Type | Description |
|-------|------|-------------|
| `x` | `float` | Player's horizontal position on the map (centered within the cell). |
| `y` | `float` | Player's vertical position on the map (centered within the cell). |
| `dir_x` | `float` | X component of the direction vector indicating where the player is facing. |
| `dir_y` | `float` | Y component of the direction vector indicating where the player is facing. |
| `plane_x` | `float` | X component of the camera plane vector, defining the field of view. |
| `plane_y` | `float` | Y component of the camera plane vector, defining the field of view. |

This structure is critical for raycasting calculations. The direction vector (`dir_x`, `dir_y`) determines where the player is looking, and the plane vector (`plane_x`, `plane_y`) determines the width of the player's view (i.e., how the 3D projection is computed).

---

### 🧱 t_data

The main structure that aggregates all core game data — including the player, map, and file information — for centralized management.

| Field | Type | Description |
|-------|------|-------------|
| `player` | `t_player` | Player structure containing position and direction data. |
| `map` | `t_map` | Map structure holding layout data and texture paths. |
| `file` | `t_file` | File structure managing the map file descriptor. |

This structure simplifies function calls by grouping all major subsystems (player, map, file) into a single entity.

---

## 📖 Description

These constants and structures form the backbone of the 2D map engine:

- `VALID_CHARS` ensures that only allowed symbols are used in the map file.  
- `t_file` abstracts file operations (opening, reading).  
- `t_map` holds the map grid and texture paths.  
- `t_player` defines the player's coordinates, direction, and camera plane for rendering.  
- `t_data` combines all major components into a unified structure for easier data management and access throughout the program.

---

## 💡 Example Usage

```c
t_file file;
file.fd = open("map.txt", O_RDONLY);

t_map map;
map.height = 0;
map.north = map.south = map.west = map.east = NULL;
map.floor = map.ceiling = NULL;

t_player player;
player.x = 5.5;
player.y = 3.5;
player.dir_x = 0;
player.dir_y = -1;
player.plane_x = 0.66;
player.plane_y = 0;

t_data data;
data.file = file;
data.map = map;
data.player = player;

printf("Player position: (%.2f, %.2f)\n", data.player.x, data.player.y);
