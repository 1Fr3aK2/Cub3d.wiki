# 📝 set_rgb

Will take a string of 3 RGB values separated by ``,`` and convert them to a ``t_rgb`` value.

## ⚙️ Parameters

| Parameter | Type | Description |
|-----------|------------|-------------------------------|
| `strrgb`  | `char *`   | The rgb value in a string.    |
| `data`    | `t_data *` | The data set.                 |

## 🔁 Returns

| Return value | Description |
|--------------|--------------------------------------------------------------|
| `t_rgb`      | The color code of the string.                                |

## 📖 Description

The `set_rgb` function takes a string as well as the data of the program and converts it into a t_rgb function, by converting each string separated by ``,`` and parsing each one to [ft_atob](https://github.com/1Fr3aK2/Cub3d/wiki/ft_atob).

Once that's done, it will use [ft_rgb](https://github.com/1Fr3aK2/Cub3d/wiki/ft_rgb) to convert the 3 new integers, into a single 32-bit code.

## 💡 Example Usage

```c
t_rgb white;

white = set_rgb("255,255,255", data);
printf("RGB color value: 0x%06X\n", white);