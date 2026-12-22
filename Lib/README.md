# FPU libraries

Prebuilt objects used to access the FPU peripheral. There is no source code for them in this repository.

| File | Extracted from | Header | MD5 |
|---|---|---|---|
| `fpu_sc_math.o` | `fpu.o` in `sc_math.lib` | `Inc/sc_math.h` | `7238bf3cad69a510f6c523dda32c955b` |
| `fpu_sc_dot.o` | `fpu.o` in `sc_dot.lib` | `Inc/sc_dot.h` | `43f73557515e9f0587cab67497107306` |

The `.lib` files are `ar` archives holding ELF objects, so `arm-none-eabi-ar x sc_math.lib` extracts `fpu.o`.
Each object above is byte-identical to the `fpu.o` in the matching `.lib` file from SDK V1.7.

## Origin

* The `.lib` files are in `Examples/FPU/FPU_Math/Source/` of Geehy's APM32F10x SDK V1.7:
  <https://global.geehy.com/uploads/tool/APM32F10x_SDK_V1.7.zip>
* The SDK V2.0.0 checkout examined for this project has the example's headers and project files,
  but not the `.lib` files.

## Licence

SDK V1.7 is distributed under the Geehy Software Package License, Version 1.2 (06 May 2022), found in
`GEEHY COPYRIGHT NOTICE.txt` in the package and copied into this folder. Among other conditions, it limits use to devices made by or for Geehy,
and asks anyone redistributing the software to keep the copyright notice and disclaimer and include the licence.
