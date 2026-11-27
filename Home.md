# Rimer SBC Single Board Computer

[![Rimer SBC manual](https://rimersbc.github.io/release/img/rimer_drawing.png)](https://rimersbc.github.io/release/)

## [User manual](https://rimersbc.github.io/release/) · [Hardware manual](https://rimersbc.github.io/release/hardware.html)

![Rimer_standatd_kbd](https://github.com/user-attachments/assets/436c0119-ff90-4918-8f22-96e86a84afa7)

The Rimer SBC is a feature-rich single-board computer built around the powerful Microchip ATSAMD51J20A microcontroller. I used it to fast Cortex-M4 applications development and a powerful tool for serial protocol evaluations. It was also used to write and experiment with a BASIC language interpreter and ZX Spectrum 48 emulator. The system is robust enough to run games, so I plan to port DOOM II and probably other DOS-era games. This documentation overviews the board's specifications, peripherals, and capabilities. The following topics refer to the software documentation as well.

### [Hackaday community](https://hackaday.io/project/202450-rimer-sbc)
### [Firmware repositories](https://github.com/orgs/RimerSBC/repositories)

## Key Features:

* Microcontroller: Atmel ATSAMD51J20A (ARM Cortex-M4F)
* Memory: 1MB Flash, 256 RAM
* Display: 3.2-inch IPS LCD (240x320 resolution) with optional capacitive touchscreen, running up to 60 FPS 
* Input: 40-key keyboard
* Storage: SD card slot,64KB I2C EEPROM
* Audio: Onboard speaker
* Connectivity: 
  * USB 2.0 via USB-C connector
  * 1x Serial port (UART, I2C) with 3.3V @ 125mA power output
  * 2x 6-lane GPIO ports with 3.3V @ 300mA each and configurable as:
    * Digital I/O
    * SPI
    * UART
    * USART
    * I2C
    * TC 
    * TCC
* Analog I/O routed to 3.5mm audio jack.
* Power:
  * External power supply via USB-C
  * Battery options:
    * 20mm x 60mm LIPO battery with onboard charger
    * 16850 battery socket with onboard charger

## Block diagram
![rimer_block_diagram](https://github.com/user-attachments/assets/f6367225-0c9c-4bf4-972a-6bf9ca003d1c)

### Refer to the [schematics](https://github.com/RimerSBC/release/wiki/Schematics) section for more details.

POWER - The power entry block contains a USB-C power + data connector, LiPo battery charger, battery connector, reverse polarity protection, and internal circuit power supplies.

DISPLAY - ST7789V2/ILI9341 based LCD interface. High-speed SPI lines are deserialized and drive parallel data to the LCD controller through a 40-pin 0.5mm FFC connector, reaching a 60 fps rate. For better performance, an IPS TFT 3.2-inch LCD Display is used.

![Rimer_LCD](https://github.com/user-attachments/assets/380c57fc-3fe8-4ee6-8dbc-8f5131f7777e)

KEYBOARD—It is a 40-switch mechanical keyboard (Kailh low-profile Choco) originally designed to be compatible with the ZX Spectrum layout. The default stickers have more common secondary character sets but can be easily customized. The keyboard is scanned by an I2C GPIO expander and connected to the microcontroller by the I2C bus.

ANALOG IO - Contains an amplified 700mW speaker output, buffered analog input and output routed to a 3.5mm audio jack.
  
DIGITAL IO - Set of configurable IO pins, current limited power outputs and an SD card socket.

MCU - The main Cortex-M4 microcontroller running at 120MHz, 64KB EEPROM for [llfs](https://github.com/RimerSBC/release/wiki/LLFS) storage, and a TWI programming port. Two SERCOMs routed to the 2.54mm 8-pin headers each.




