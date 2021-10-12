This section will help you get started with compiling and flashing the code to the octa boards.

[[_TOC_]]

### Compiling

#### arm-none-eabi-gcc

The arm-none-eabi-gcc (**version 9-2019-q4-major**) compiler has to be installed ([windows download](https://developer.arm.com/-/media/Files/downloads/gnu-rm/9-2019q4/gcc-arm-none-eabi-9-2019-q4-major-win32-sha2.exe?revision=ba95cefa-1880-4932-94d4-ebf30ad3f619&hash=18BF26422E332BC082A13285C01973043324C19A)). For it to work in every folder, it has to be added to the PATH variable.\
On linux, the **arm-none-eabi-gcc** (9_2019_q4_major-1) package is recommended.\
On Arch linux, the package **arm-none-eabi-newlib** is also required.

Once installed, the code can be compiled using the [make commands](##Make-Command-Overview).

#### GNU Make

To support the [make commands](#make-command-overview) on Windows, the [gnuwin32](http://gnuwin32.sourceforge.net/packages/make.htm) package has to be installed.\
This binary folder also has to be added to the PATH variable.\
On Linux, Make should work as is.

### Flashing

With the on board debugger of the `Nucleo` board supporting both `ST-Link` and `J-Link` firmware, both are supported in the octa-stack.

#### ST-Link

Out of the box, the on board debugger of the `Nucleo` board comes with `ST-Link` installed on it.\
To flash with the `ST-Link` debugger, the `STM32CubeProgrammerCLI` binaries are provided with the octa-stack.\
Make sure the [ST-Link usb drivers](https://www.st.com/en/development-tools/stsw-link009.html) are installed.

#### Switching between ST-Link and J-Link

To switch between `ST-Link` and `J-Link` and vice versa, a [ST-Link Reflash Utility](https://www.segger.com/products/debug-probes/j-link/models/other-j-links/st-link-on-board/) is provided by Segger.\
This tool does only work on Windows, but can be used in a Windows Virtual Machine on linux as well.

#### J-Link

Once switched to `J-Link` tools from the [J-Link Software and Documentation Pack](https://www.segger.com/downloads/jlink#J-LinkSoftwareAndDocumentationPack) can be used with the onboard debugger.\
This is particularly useful for debugging in [vscode](#cortex-debug-extension).

### Make Command Overview

Every make command has to be run from the folder of the target application.\
`make flash` support is provided for both `ST-Link` and `J-Link`, allowing for independency of editor/IDE and the option to work entirely in the CLI.

- **make**: this command will compile the code to a binary
- **make clean**: this command cleans up the build folder
- **make clean all**: this command cleans up the build folder, as well as recompile everything
- **make flash-st**: this command compiles the code and flashes the binary using [ST-Link](#ST-Link)
- **make flash-jlink**: this command compiles the code and flashes the binary using [J-Link](#J-Link)

### vscode support

Due to its flexibility, [vscode](https://code.visualstudio.com/) is suggested as IDE.\
A `.vscode` folder is provided for building and flashing/debugging support.

#### tasks.json

This file contains make and make clean all tasks for every application in the stack. These tasks can be ran by using the `ctrl+Shift+B` keyboard shortcut.

#### cortex-debug extension

The [cortex-debug](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) extension is particularly useful for debugging applications. It allows the user to set breakpoints, watch variables, registers, memory etc. This extension only works with [J-Link](#J-Link) installed on the onboard debugger.

#### launch.json

This file contains a launch tasks for every application in the octa-stack. After compiling the binary, it can be flashed and debugged by pressing the `F5` button and selecting the correct binary.