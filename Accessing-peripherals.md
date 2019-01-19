Most of the peripherals are accessed by the microcontroller via the system bus. The system bus consists of a 16-bit address bus and an 8-bit data bus. The peripherals themselves generally don't implement a similar bus, rather the proprietary gate array (IC18 in service notes) assists with signaling as needed.

The addresses of important peripherals and their usage are described below.

### 0x8000 - 0x8008: LCD
Communication with the LCD is handled entirely by the IC18 gate array. The first byte the MCU writes defines the location to which data will be written in the LCD's internal memory. The following 8 bytes are then written to that location. See LCD page for more details (todo).

### 0xe000 - 0xe7ff: Cartridge port
Simple read/write bus - the cartridge has a 2kB address space, which the MCU can read and write as needed. One patch ('tone' in Rolandian) can stored in 32 bytes, so the cartridge can store 64 patches.

