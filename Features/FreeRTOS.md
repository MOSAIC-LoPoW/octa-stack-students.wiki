[[_TOC_]]

# STM32 Cube & FreeRTOS

The stack uses [STM32 Cube](https://www.st.com/en/ecosystems/stm32cube.html), mainly for it's  Hardware Abstraction Layers (HAL) and Middleware components such as RTOS (i.e. FreeRTOS with CMSIS-OS API).

A [User Manual on developing applications on STM32Cube with RTOS](https://www.st.com/content/ccc/resource/technical/document/user_manual/2d/60/ff/15/8c/c9/43/77/DM00105262.pdf/files/DM00105262.pdf/jcr:content/translations/en.DM00105262.pdf) is provided by ST. It gives a great explanation of the structure

# CMSIS OS

As described in the user manual above, the CMSIS-RTOS module is used in the STM32Cube middleware layer. More info about the CMSIS-OS API can also be found on their
[documentation page](http://www.keil.com/pack/doc/CMSIS/RTOS/html/index.html).

# Stack integration using makefiles

The `USE_RTOS_SCHEDULER` is set by default, but can be disabled by setting to zero in the [application Makefile](Features/Makefiles#use-rtos-scheduler)