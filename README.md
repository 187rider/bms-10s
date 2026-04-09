# BMS-10S Logic Analyzer Test Firmware

This repository contains the foundational bench-testing firmware for the custom 10S Battery Management System (BMS) board based on the **STM32G431CBU6** microcontroller.

Currently, the firmware is configured as a test sketch that continually loops and outputs traffic on all primary peripheral channels. This gives developers the ability to easily verify board traces and pinout mappings using a logic analyzer or oscilloscope before installing peripheral chips.

## Features Currently Implemented

*   **GPIO Output Testing**: Continuously toggles control pins, including LED statuses, pre-charge enables, and control bit signals across Port A and Port B.
*   **Continuous I2C Bus Toggling**: Transmits sample bytes to slave address `0xA0` on SCL (`PC4`) and SDA (`PA8`). Internal pull-ups are enabled to prevent lockout if external physical pull-ups are not yet populated. 
*   **FDCAN Protocol Probing**: FDCAN1 is initialized in `FDCAN_MODE_EXTERNAL_LOOPBACK`. This allows CAN packets to be output repeatedly on `PA12` without needing a CAN Transceiver or secondary node to acknowledge (ACK) the packet, effectively bypassing the normal instant Bus-off failure.
*   **ADC to UART Transmissions**: Reads 5 continuous ADC channels natively via DMA (covering `ISENSE_ADC`, `VBAT_ADC`, `TS1_ADC`, `TS2_ADC`, and `FET_TEMP_ADC`). To allow visibility via an external logic analyzer, these analog integers are translated to standard ASCII text and pushed out over `USART1_TX` (`PA9` at 115200 Baud). 

## Build Instructions

This project targets bare-metal `arm-none-eabi-gcc` and standard Makefiles (generated via STM32CubeMX).

```bash
# To compile the firmware:
make

# Once compiled successfully, flash the output .bin/.hex file 
# via your preferred ST-Link tool or IDE inside the `build/` directory
```

## IDE & Generation
If regenerating code through STM32CubeMX:
1. Ensure the Makefile generator is selected.
2. Validate that the Linker Script (`LDSCRIPT` in the `Makefile`) accurately points to `STM32G431XX_FLASH.ld` rather than an empty output skeleton.
3. Be aware that manually written `GPIO_PULLUP` properties in arbitrary generated HAL sections (like `hal_msp.c`) may reset and need to be reapplied.
