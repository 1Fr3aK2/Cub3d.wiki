# 🗂️ Structures Overview

## **`struct t_file`**

This structure is used to store information related to file handling.

| Field | Type | Description |
|--------|------|-------------|
| `fd` | `int` | File descriptor used to check if the file exists and has been successfully opened. |

---

## **`struct t_map`**

This structure stores all the data related to the game map, both before and after parsing.

| Field | Type | Description |
|--------|------|-------------|
| `buffer` | `char **` | Array of strings that stores the map in its **initial state** (before parsing). |
| `map` | `char **` | Array of strings that stores the map in its **final state**, after parsing is complete. |
| `temp_map` | `char **` | Temporary map used during **flood fill validation** to check if the map is closed and valid. |
| `north` | `char *` | Path to the **north texture**. |
| `south` | `char *` | Path to the **south texture**. |
| `west` | `char *` | Path to the **west texture**. |
| `east` | `char *` | Path to the **east texture**. |
| `floor` | `char *` | RGB values or color data for the **floor**. |
| `ceiling` | `char *` | RGB values or color data for the **ceiling**. |
| `height` | `int` | Number of lines (rows) in the map. |

---

## **`struct t_data`**

The main structure that centralizes access to other components of the program.

| Field | Type | Description |
|--------|------|-------------|
| `map` | `t_map` | Object that contains all the map-related data and textures. |
| `file` | `t_file` | Object that contains file-related information (descriptor, etc.). |

---
