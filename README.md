# ft_printf

My own implementation of the C standard library's `printf` function, built as part of
the 42 İstanbul curriculum.

```c
int ft_printf(const char *format, ...);
```

It prints formatted output to the standard output and returns the number of characters
printed, just like the original `printf`.

## Supported conversions

| Specifier | Prints |
|---|---|
| `%c` | A single character |
| `%s` | A string (prints `(null)` for a NULL pointer) |
| `%p` | A pointer address in hexadecimal, e.g. `0x7ffd5c3a` (prints `(nil)` for NULL) |
| `%d` / `%i` | A signed decimal integer |
| `%u` | An unsigned decimal integer |
| `%x` / `%X` | A number in lowercase / uppercase hexadecimal |
| `%%` | A percent sign |

## Example

```c
#include "ft_printf.h"

int main(void)
{
    int n = ft_printf("Hello %s! %d in hex is %x%c", "world", 42, 42, '\n');
    ft_printf("That was %d characters.\n", n);
    return (0);
}
```

```
Hello world! 42 in hex is 2a
That was 29 characters.
```

## Build & use

The project builds a static library:

```bash
make            # creates libftprintf.a
```

```bash
cc main.c -L. -lftprintf -o program
```

## What is a variadic function?

Most C functions take a fixed number of arguments. A **variadic function** can take a
**variable number of arguments**, which is marked with `...` in its declaration:

```c
int ft_printf(const char *format, ...);
```

This is what lets `printf` accept one argument or ten, depending on the format string:

```c
ft_printf("Hi\n");                      // only the format string
ft_printf("%d + %d = %d\n", 1, 2, 3);   // format string + 3 numbers
```

The function itself does not know how many arguments it received or what their types are.
It learns this from the **format string**: each `%` specifier tells it to read one more
argument and what type to read it as. The arguments are accessed with macros from
`<stdarg.h>`:

| Macro | Purpose |
|---|---|
| `va_list` | A variable that keeps track of the remaining arguments |
| `va_start` | Starts reading the arguments after the last fixed parameter |
| `va_arg` | Returns the next argument as the given type, e.g. `va_arg(args, int)` |
| `va_end` | Cleans up when done |

Because the type comes from the format string, a wrong specifier (for example `%d` for a
string) leads to undefined behaviour. This is why the compiler warns about mismatched
`printf` arguments.

## How it works

- **Variadic arguments:** the arguments are read one by one with `va_arg`, as explained above.
- **Parsing the format string:** normal characters are printed directly. When a `%` is found,
  the next character decides which helper function prints the next argument.
- **Number conversion with recursion:** decimal and hexadecimal numbers are printed digit by
  digit using recursion, so no temporary buffer is needed. `INT_MIN` is handled as a special case.
- **Counting:** every helper returns how many characters it wrote, and these are summed up
  to give the final return value.

## Files

```
ft_printf.c     # main function and conversion dispatch
ft_ofuncts.c    # helpers for strings, numbers, hex and pointers
ft_printf.h     # header
```

## Author

**staylan**, 42 İstanbul
