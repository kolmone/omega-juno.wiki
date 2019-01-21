Most of the peripherals are accessed by the microcontroller via the system bus. The system bus consists of a 16-bit address bus and an 8-bit data bus. The peripherals themselves generally don't implement a similar bus, rather the proprietary gate array (IC18 in service notes) assists with signaling as needed.

The addresses of peripherals and their usage are described below.

### 0x6000 - 0x67ff: Preset RAM
2kB storage for user preset storage (the 'MEMORY' category on the front panel). One tone can stored in 31 bytes, and the RAM stores 64 presets.

### 0x8000 - 0x8008: LCD
Communication with the LCD is handled entirely by the IC18 gate array. The first byte the MCU writes defines the location to which data will be written in the LCD's internal memory. The following 8 bytes are then written to that location. See LCD page for more details (todo).

### 0x9000 - 0x90ff: Digital-to-analog converter & analog sample-and-hold
This is one of the MCU's primary interfaces to the actual synthesizer, as this is how the various control values for the VCFs and VCAs are converted from digital representation to the analog world. The addressing here is a bit more complex, and to achieve higher precision D/A conversion the four least significant bits of the address bus are combined with the 8-bit data bus value into a single 12-bit value. See D/A conversion page for more details (todo).

### 0xa000: Panel buttons
Panel buttons are read by the MCU one row at a time (T0-T3 in the service notes). The MCU writes the identifier for the row it wants to read, and then by reading the same address it receives the status of that row. The read value is active high - when a button is pressed, the corresponding bit is '1'.

### 0xb000: Analog-to-digital converter
The MCU controls which of the A/D converter's inputs (pitch bender, modulation, aftertouch, expression pedal) is sampled by writing a value into this address. After some time the MCU can read the converted value from the same address.

### 0xc000 - 0xc00f: Oscillator controls
This address range is used to control the various oscillator parameters, from oscillator waveforms and pulse width to pitch.

### 0xd000: Latch IC13
This latch is used to hold various values with no relation to each other. The MCU simply writes a byte of data to the address with each bit representing a specific functionality, and the latch keeps those values at its output. The latch outputs control the front panel LEDs, chorus (on/off), high pass filter state and the 'bender clock' used to increase pitch bend precision.

### 0xe000 - 0xe7ff: Cartridge port
Simple read/write bus - the cartridge has a 2kB address space, which the MCU can read from and write to as needed. As with the preset RAM, this can hold 64 presets.