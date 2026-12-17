# Custom `_printf` in C

A custom C implementation of the standard library `printf` function built from scratch using variadic argument handling (`stdarg.h`) and buffered/character output (`_putchar`).

## Supported Conversion Specifiers

Verified directly against `printf.c`:
- `%c`: Prints a single character (`int` promoted from `char`)
- `%s`: Prints a null-terminated string (`char *`)
- `%d`, `%i`: Prints signed decimal integers (`int`)
- `%%`: Prints a literal `%` character

Returns the total number of characters printed, or `-1` on invalid/null format strings.

## Project Structure

```text
printf/
├── printf.c      # Core _printf format parser and dispatcher
├── functions1.c  # Character, string, and percent helpers
├── functions2.c  # Signed integer printing helpers
├── main.h        # Shared function prototypes and standard headers
├── main.c        # Usage and edge-case test harness
├── .gitignore
├── LICENSE
└── README.md
```

## Build & Run

```bash
git clone https://github.com/tahaaa22/printf.git
cd printf
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c -o custom_printf
./custom_printf
```

## Example

```c
#include "main.h"

int main(void)
{
    int len = _printf("Hello %s! Count: %d (%%)\n", "world", 42);
    _printf("Printed %i characters.\n", len);
    return (0);
}
```

## Author & License

- [Ahmed Wis](https://github.com/tahaaa22)
- Released under the [MIT License](LICENSE).
