# FPU libraries

Prebuilt objects used to access the FPU peripheral. There is no source code for them in this repository.

| File | Extracted from | Header | MD5 |
|---|---|---|---|
| `fpu_sc_math.o` | `fpu.o` in `sc_math.lib` | `Inc/sc_math.h` | `7238bf3cad69a510f6c523dda32c955b` |
| `fpu_sc_dot.o` | `fpu.o` in `sc_dot.lib` | `Inc/sc_dot.h` | `43f73557515e9f0587cab67497107306` |

The `.lib` files are `ar` archives holding ELF objects, so `arm-none-eabi-ar x sc_math.lib` extracts `fpu.o`.
Each object above was compared with the `fpu.o` in a copy of the matching `.lib` file dated 2022-02-16, and the checksums were identical.

## Origin

* The original download location of the `.lib` files is unknown, and their licence terms are not recorded.
* The API matches the headers in Geehy's FPU example, `Examples/Board_APM32F103_Mini/FPU/FPU_Math`
  in the [APM32F10x SDK](https://github.com/GeehySemi/APM32F10x_SDK), so they are likely Geehy's libraries.
* The SDK V2.0.0 checkout examined for this project contained the headers and project files but not the `.lib` files.
