# 📝 set_fc_rgb

Parses and sets the RGB color values for the floor and ceiling based on the map data, converting string-based color definitions into integer RGB representations.

## ⚙️ Parameters

| Parameter | Type     | Description |
|-----------|----------|-------------|
| `data`    | `t_data*`| Pointer to the main game data structure that contains the map information and texture data. |

## 🔁 Returns

| Return value | Description |
|--------------|-------------|
| `bool`       | Returns `true` if both ceiling and floor RGB values are successfully set, or `false` if an error occurs. |

## 📖 Description

The `set_fc_rgb` function converts the ceiling and floor color values from string format (e.g., `"220,100,0"`) into integer RGB format using the helper function [`set_rgb`]().  

- It first ensures that the `data` pointer is valid.  
- Then it processes the ceiling color string (`data->map.ceiling`) and sets `data->map.rgb_ceiling` accordingly.  
- If the RGB value is successfully assigned, the original `data->map.ceiling` string is **freed** and set to `NULL`.  
- This step prevents **double free** errors later when the map is deallocated at the end of the program.  
- The same logic is applied to the floor color string (`data->map.floor`), converting and freeing it safely.  

If any RGB conversion fails (e.g., invalid format or memory allocation issue), the function returns `false`.

## 💡 Example Usage

```c
t_data data; // Main game data structure
data.map.ceiling = ft_strdup("220,100,0");
data.map.floor = ft_strdup("100,50,20");

if (set_fc_rgb(&data)) {
    printf("RGB colors for ceiling and floor set successfully!\n");
} else {
    printf("Failed to set RGB colors.\n");
}
