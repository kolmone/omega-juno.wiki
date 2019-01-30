The 16-character LCD module used in the Alpha Juno is the Sharp LM16155, which is based on the [Hitachi HD44780 controller](https://en.wikipedia.org/wiki/Hitachi_HD44780_LCD_controller). The datasheet for the LCD module can be found for example [here](https://www.hobbielektronika.hu/forum/getfile.php?id=214400).

# Accessing the LCD
Communication with the LCD is handled by the custom IC18 gate array, with which the MCU itself communicates. From the MCU's perspective the LCD is a write-only device appearing at addresses from 0x8000 to 0x8008. The accesses are also strictly formed: the MCU always writes data to all nine locations, after which it waits a while for the display to be updated. The value at address 0x8000 seems to be always written to the LCD, while the values at addresses 0x8001-0x8008 are only written if their most significant bit is '0' (to be clarified).

Despite visually being one 16-character line, text on the display is considered as two rows of eight characters. Each row has eight visible characters and eight additional characters that can be shown by shifting the display.

## Example of writing text to the LCD
To write the text '\*\*ALPHA-JUNO-2\*\*' on the LCD, the following procedure should be followed:
* Write 0x80 to 0x8000. This command will set the LCD RAM write address to first character of display.
* Write characters '**ALPHA-' to addresses 0x8001 to 0x8008
* Wait for IC18 to send data to the LCD (around 50us)
* Write 0xc0 to 0x8000. Sets LCD RAM write address to 9th character of display (first on the second "row").
* Write characters 'JUNO-2**' to addresses 0x8001 to 0x8008
* Wait for IC18 to send data to the LCD (around 50us)

## Example of writing a control message to the LCD
Following procedure writes a command to the LCD telling the cursor to blink:
* Write 0x0f to 0x8000. The least significant bit is the 'cursor blink' enable.
* Write 0x8f to 0x8001-0x80008. These messages will not be actually written to the LCD, since the MSB is set.
* Wait for IC18 to send the command to the LCD (around 15us)