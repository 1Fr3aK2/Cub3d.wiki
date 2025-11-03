# 📝 check_load_textures

Checks if all required textures and ceiling/floor colors are loaded in the map structure.

## Parameters

| Parameter | Type     | Description                                      |
|-----------|----------|--------------------------------------------------|
| `map`     | `t_map *` | Pointer to the map structure to be validated. Must be non-NULL. |

## Returns

| Return value | Description |
|--------------|-------------|
| `true`       | All textures (`north`, `south`, `east`, `west`) and ceiling/floor colors are properly loaded. |
| `false`      | At least one texture or ceiling/floor color is missing, or the `map` pointer is NULL. |

## Description

The `check_load_textures` function verifies that the map structure contains all necessary textures and ceiling/floor colors before starting the game. It performs the following checks:

1. Checks if the `map` pointer is NULL. If it is, returns `false`.  
2. Checks that all four wall textures (`north`, `south`, `east`, `west`) are loaded. If any is missing, returns `false`.  
3. Checks that both ceiling and floor colors are set. If either is missing, returns `false`.  
4. Returns `true` only if all textures and colors are valid.

> ⚠️ Note: There was a duplicate check for `map->east` and `map->ceiling` in the original code. Make sure to verify if `map->west` and `map->floor` should be checked instead.

## Example Usage

```c
t_map my_map;

// Initialize map and load textures...

if (!check_load_textures(&my_map))
{
    printf("Error: not all textures or colors are loaded.\n");
    return -1;
}

// Proceed with game initialization
