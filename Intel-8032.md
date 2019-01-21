The MCU controlling the Alpha Juno synthesizer is the Intel 8032AH. It is part of the [MCS-51 series of 8-bit microcontrollers](https://en.wikipedia.org/wiki/Intel_MCS-51), of which there is plenty of information available on the internet. Compared to the original 8051, the 8032 differs by having its program memory on an external ROM chip. The MCU has 40 I/O pins, and on the Alpha Juno it is run on an external 12MHz clock crystal.

## Ports
The 8032 has four 8-bit I/O ports, from P0 to P3. Of these P0 and P2 are used as the system bus for reading and writing data, P1 is used as inputs for reading various switches etc. and P3 contains various utility I/Os such as interrupts and serial ports. These are described further in the [Other I/O section](#other-io).

### Ports 0 and 2: System bus
The MCS-51 architecture has a 16-bit address bus and an 8-bit data bus. At the start of a read or write operation port 0 contains the lower byte of the address while port 2 is set to the higher address byte. The MCU then signals for the lower address byte to be [latched](#ale), after which the MCU can P0 to a data value in case of a write operation, or wait for data to be set on the P0 bus if it is performing a read operation. The instruction set contains instructions with both 8- and 16-bit addresses. In the case of an 8-bit operation, P2 has to be manually set to the correct value before the operation.

### Port 1: Digital inputs
Port 1 is used for various digital inputs. They are described in more detailed in the table below. All bits function active low, i.e. when a switch is in the 'on' position, the corresponding bit on P1 is zero.

| Bit    | Name          | Description  |
| :----: |:-------------| :-----|
| P1.0 | Preset button | Used to recognize when the 'preset' group button is pressed. |
| P1.1 | Memory button      | Used to recognize when the 'memory' group button is pressed. |
| P1.2 | Cartridge button   | Used to recognize when the 'cartridge' group button is pressed. |
| P1.3 | Pedal switch | Used to detect when a switch pedal is activated. |
| P1.4 | Pedal hold      | Used to detect when a hold pedal is pressed. |
| P1.5 | Protect switch      | Used to detect the position of the memory protection switch. |
| P1.6 | Encoder direction | When an encoder interrupt is received, the value of this indicates the encoder rotation direction. 0 is clockwise, 1 counter-clockwise. |
| P1.7 | Cartridge sense      | Used to recognize when a memory cartridge is inserted in the slot. |

## Other I/O
The I/O not handled by the ports 0, 1 or 2 are described here.

### ALE
The ALE signal is used by the MCU to designate when port 0 contains the lower 8 bits of an address ready to be latched. Due to the microcontroller's architecture, the ALE signal has a rising edge fairly consistent at 1/6 of the rate of the main clock (see [Circuits Today](http://www.circuitstoday.com/8051-microcontroller) for details). This detail is abused on the Alpha Juno by using the ALE signal as the clock for the IC18 gate array. Thus **any replacement for the original MCU will not only need to implement the address latching behavior during external reads and writes, but also output consistent clock signal when no reads or writes are performed**.