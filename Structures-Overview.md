# 🗂️ Structures Overview

This section defines constants and structures used for representing a 2D map, its textures, and file handling.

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

## 📖 Description

These constants and structures provide the foundation for reading, storing, and processing a 2D map for a game or rendering engine.  

- `VALID_CHARS` ensures only allowed characters are used in the map.  
- `t_file` abstracts file operations.  
- `t_map` holds the map layout, texture paths, and related temporary buffers used during parsing and validation.  

## 💡 Example Usage

```c
t_file file;
file.fd = open("map.txt", O_RDONLY);

t_map map;
map.height = 0;
map.north = map.south = map.west = map.east = NULL;
map.floor = map.ceiling = NULL;

// buffer and map will be allocated later during map reading
