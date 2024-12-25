# Rimer SPC Single Board Computer

The Rimer SPC is a feature-rich single-board computer built around the powerful Microchip ATSAMD51J20A microcontroller. I used it to fast Cortex-M4 applications development and a powerful tool for serial protocol evaluations. It was also used to write and experiment with a BASIC language interpreter and ZX Spectrum 48 emulator. The system is robust enough to run games, so I plan to port DOOM II and probably other DOS-era games. This documentation overviews the board's specifications, peripherals, and capabilities. The following topics refer to the software documentation as well.

Key Features:

* Microcontroller: Atmel ATSAMD51J20A (ARM Cortex-M4F)
* Memory: 1MB Flash, 256 RAM
* Display: 3.2-inch IPS LCD (240x320 resolution) with optional capacitive touchscreen, running up to 60 FPS 
* Input: 40-key keyboard
* Storage: SD card slot,64KB I2C EEPROM
* Audio: Onboard speaker
* Connectivity: 
>* USB 2.0 via USB-C connector
>* 1x Serial port (UART, I2C) with 3.3V @ 125mA power output
>* 2x 6-lane GPIO ports configurable as:
>* Digital I/O
* > SPI
* > UART
* > USART
* > I2C
* > TC 
* > TCC





Power:

External power supply via USB-C

Battery options:

20mm x 60mm LIPO battery with onboard charger

16850 battery socket with onboard charger


                                +-------------------------+
                                |       Rimer SPC        |
                                +-------------------------+
                                |                         |
                                |   +-----------------+   |
                                |   |  ATSAMD51J20A   |   |
                                |   +-----------------+   |
                                |                         |
   +------+   +-----+   +-----+   +-----+   +--------+     |
   | USB-C|---|Power|---|Charger|---|Battery|---     |     |
   +------+   +-----+   +-----+   +-----+   +--------+     |
                                |                         |
   +------+                   +-----+                   +-----+
   |Serial|-------------------| GPIO|-------------------| GPIO|
   | Port |                   |(x12)|                   |(x12)|
   +------+                   +-----+                   +-----+
                                |                         |
   +-----+   +-----+           +-----+                   |
   |Keyboard|---|  ...  |---------|  ...  |---------------+
   +-----+   +-----+           +-----+                   |
                                |                         |
            +-----------------+   +-----+                |
            |  Touchscreen     |---| LCD |----------------+
            +-----------------+   +-----+
                                |                         |
                        +-------+   +-----+                |
                        | Speaker|---|  ...  |---------------+
                        +-------+   +-----+
                                |                         |
                        +-------+                         |
                        | SD Card|------------------------+
                        +-------+

