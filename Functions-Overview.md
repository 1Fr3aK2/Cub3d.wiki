# 🗂️ Functions Overview

This page provides an index of all documented functions. Click on a function to see its full documentation.

## Functions List

## 📂 src/errors

- 📂 errors.c
  - [exit_error](https://github.com/1Fr3aK2/Cub3d/wiki/exit_error)

## 📂 src/hooks

- 📂 keys.c
  - [handle_keypress](https://github.com/1Fr3aK2/Cub3d/wiki/handle_keypress)
  - [handle_keyrelease](https://github.com/1Fr3aK2/Cub3d/wiki/handle_keyrelease)
  - [press_x](https://github.com/1Fr3aK2/Cub3d/wiki/press_x)

## 📂 src/init

- 📂 init.c
  - [init_struct](https://github.com/1Fr3aK2/Cub3d/wiki/init_struct)
  - [data_s](https://github.com/1Fr3aK2/Cub3d/wiki/data_s)

## 📂 src/mlx
   
- 📂 init_mlx.c
     - [init_mlx](https://github.com/1Fr3aK2/Cub3d/wiki/init_mlx)

## 📂 src/parsing

- 📂 file/check_file.c
  - [check_map_name](https://github.com/1Fr3aK2/Cub3d/wiki/check_map_name)

- 📂 map/check_map
  - 📂 check_map_utils.c
    - [is_valid](https://github.com/1Fr3aK2/Cub3d/wiki/is_valid)
    - [check_surroundings](https://github.com/1Fr3aK2/Cub3d/wiki/check_surroundings)
    - [flood_fill_map](https://github.com/1Fr3aK2/Cub3d/wiki/flood_fill_map)
    - [verify_texture](https://github.com/1Fr3aK2/Cub3d/wiki/verify_texture)

  - 📂 check_map.c
    - [check_map](https://github.com/1Fr3aK2/Cub3d/wiki/check_map)
    - [check_valid_chars](https://github.com/1Fr3aK2/Cub3d/wiki/check_valid_chars)
    - [check_player](https://github.com/1Fr3aK2/Cub3d/wiki/check_player)
    - [alloc_temp_map](https://github.com/1Fr3aK2/Cub3d/wiki/alloc_temp_map)
    - [set_bool](https://github.com/1Fr3aK2/Cub3d/wiki/set_bool)

  - 📂 checks_utils.c
    - [check_textures](https://github.com/1Fr3aK2/Cub3d/wiki/check_textures)
    - [check_rgb](https://github.com/1Fr3aK2/Cub3d/wiki/check_rgb)
    - [check_range](https://github.com/1Fr3aK2/Cub3d/wiki/check_range)
    - [is_player_char](https://github.com/1Fr3aK2/Cub3d/wiki/is_player_char)

- 📂 map/get_map
  - 📂 get_map.c
    - [get_lines](https://github.com/1Fr3aK2/Cub3d/wiki/get_lines)
    - [get_map](https://github.com/1Fr3aK2/Cub3d/wiki/get_map)
    - [start_buffer](https://github.com/1Fr3aK2/Cub3d/wiki/start_buffer)
    - [alloc_buffer](https://github.com/1Fr3aK2/Cub3d/wiki/alloc_buffer)
  - 📂 parse_map.c
    - [parse_map](https://github.com/1Fr3aK2/Cub3d/wiki/parse_map)
    - [set_map](https://github.com/1Fr3aK2/Cub3d/wiki/set_map)
    - [alloc_map](https://github.com/1Fr3aK2/Cub3d/wiki/alloc_map)

- 📂 map/init_map.c
  - [init_map](https://github.com/1Fr3aK2/Cub3d/wiki/init_map)
  - [set_fc_rgb](https://github.com/1Fr3aK2/Cub3d/wiki/set_fc_rgb)
  - [get_max_w](https://github.com/1Fr3aK2/Cub3d/wiki/get_max_w)

- 📂 player/init_player.c
  - [init_player](https://github.com/1Fr3aK2/Cub3d/wiki/init_player)
  - [set_player_direction](https://github.com/1Fr3aK2/Cub3d/wiki/set_player_direction)
  - [set_directions](https://github.com/1Fr3aK2/Cub3d/wiki/set_directions)

## 📂 src/player

- 📂 player/move.c
  - [is_wall](https://github.com/1Fr3aK2/Cub3d/wiki/is_wall)
  - [move_forward](https://github.com/1Fr3aK2/Cub3d/wiki/move_forward)
  - [move_backward](https://github.com/1Fr3aK2/Cub3d/wiki/move_backward)
  - [move_left](https://github.com/1Fr3aK2/Cub3d/wiki/move_left)
  - [move_right](https://github.com/1Fr3aK2/Cub3d/wiki/move_right)

- 📂 player/render_player.c
  - [draw_player_pos](https://github.com/1Fr3aK2/Cub3d/wiki/draw_player_pos)
  - [set_bit](https://github.com/1Fr3aK2/Cub3d/wiki/set_bit)
  - [rotate_left](https://github.com/1Fr3aK2/Cub3d/wiki/rotate_left)
  - [rotate_right](https://github.com/1Fr3aK2/Cub3d/wiki/rotate_right)
  - [movements](https://github.com/1Fr3aK2/Cub3d/wiki/movements)

## 📂 src/render

- 📂 render/colors.c
  - [set_rgb](https://github.com/1Fr3aK2/Cub3d/wiki/set_rgb)

- 📂 render/minimap.c
  - [draw_sq](https://github.com/1Fr3aK2/Cub3d/wiki/draw_sq)
  - [condition](https://github.com/1Fr3aK2/Cub3d/wiki/condition)
  - [draw_minimap](https://github.com/1Fr3aK2/Cub3d/wiki/draw_minimap)

- 📂 render/paint.c
  - [set_limits](https://github.com/1Fr3aK2/Cub3d/wiki/set_limits)
  - [paint_init](https://github.com/1Fr3aK2/Cub3d/wiki/paint_init)
  - [set_dimensions](https://github.com/1Fr3aK2/Cub3d/wiki/set_dimensions)

- 📂 render/render.c
  - [set_color](https://github.com/1Fr3aK2/Cub3d/wiki/set_color)
  - [paint_bg](https://github.com/1Fr3aK2/Cub3d/wiki/paint_bg)
  - [set_fc](https://github.com/1Fr3aK2/Cub3d/wiki/set_fc)
  - [render](https://github.com/1Fr3aK2/Cub3d/wiki/render)

- 📂 render/vertice.c
  - [compass_setter](https://github.com/1Fr3aK2/Cub3d/wiki/compass_setter)

## 📂 src/textures

- 📂 set_textures.c
  - [check_load_textures](https://github.com/1Fr3aK2/Cub3d/wiki/check_load_textures)          
  - [set_texture](https://github.com/1Fr3aK2/Cub3d/wiki/set_texture)

## 📂 src/utils

- 📂 utils.c
  - [close_fds](https://github.com/1Fr3aK2/Cub3d/wiki/close_fds)
  - [ft_isnumber](https://github.com/1Fr3aK2/Cub3d/wiki/ft_isnumber)       
  - [ft_stralen](https://github.com/1Fr3aK2/Cub3d/wiki/ft_stralen)
  - [replace_all_tabs](https://github.com/1Fr3aK2/Cub3d/wiki/replace_tabs)
  - [ft_rgb](https://github.com/1Fr3aK2/Cub3d/wiki/ft_rgb)
  - [ft_atob](https://github.com/1Fr3aK2/Cub3d/wiki/ft_atob)

- 📂 frees.c
  - [free_arr](https://github.com/1Fr3aK2/Cub3d/wiki/free_arr)
  - [free_map](https://github.com/1Fr3aK2/Cub3d/wiki/free_map)
  - [free_file](https://github.com/1Fr3aK2/Cub3d/wiki/free_file)
  - [free_mlx](https://github.com/1Fr3aK2/Cub3d/wiki/free_mlx)
  - [free_all](https://github.com/1Fr3aK2/Cub3d/wiki/free_all)

---

> ⚡ Tip: To add a new function, create a new page for it (e.g., `new_function_name`) and add a link here.
