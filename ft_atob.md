# 📝 ft_atob

similar to ``atoi`` but instead of a 32 bit integer, it converts to a unsigned 8-bit integer.

## ⚙️ Parameters

| Parameter | Type     | Description |
|-----------|----------|-------------------------------|
| `str`     | `char *` | The decimal number in string. |

## 🔁 Returns

| Return value | Description |
|--------------|--------------------------------------------------------------|
| `uint8_t`    | A 8-bit unsigned integer representing the string in decimal. |

## 📖 Description

The `ft_atob` function takes a string and converts it into a 8-bit integer number.

This produces a memory value compact enough as to not demand a huge size of memory.

The function checks if the length of the number is bigger than 3, and if the number is bigger than ``255``, and if so it will return 0.

## 💡 Example Usage

```c
uint8_t    byte;

byte = ft_atob("120");
printf("The converted number, is %d\n", (int)byte);