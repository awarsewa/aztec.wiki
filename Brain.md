## Introduction
The missing control logic of the pinball machine was replaced by a microcontroller. For the many input signals the µC needs to process and the relays it needs to control, I designed a simple PCB. The program running on the µC is more or less a virtual copy of the original Williams® schematic diagram. In the following, you'll learn about these and see what makes up the brain of the Frankenstein aztec machine. In brain anatomy, the PCB is briefly introduced and its input and output mappings are given. In brain physiology, you can learn about the source code. Enjoy!

### Course Materials
[🍫 Brain schematics and PCB layout (KiCAD)](https://github.com/awarsewa/aztec/tree/main/kicad)

[🍫 AZTEC schematic diagram (links to ipdb.org)](https://www.ipdb.org/files/119/Williams_1976_Aztec_Schematic_Diagram_continuous.pdf)

[🍫 AZTEC instruction manual (links to ipdb.org)](https://www.ipdb.org/files/119/Williams_1976_Aztec_Instruction_Manual.pdf)

## Anatomy
Here's a KiCAD rendering of the PCB with functional segments framed in different colors:

<img src="https://github.com/awarsewa/aztec/blob/main/docs/images/aztec_pcb_rendering.png" width="600">

### Microcontroller
* Its an Atmel® ATmega644PA 8-bit microcontroller. Nothing fancy. Just about enough for this project. 
* See the [datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/ATmega164A_PA-324A_PA-644A_PA-1284_P_Data-Sheet-40002070B.pdf) for details.
### Power Supply / ISP / Reset
* The board runs on +5V, is secured by a 500 mA fuse, has a standard 10-pin ISP header and some status LEDs
* An optocoupler can be used for zero-crossing detection of the 24 VAC power line (it isn't yet)
### Input Section
* Debounce filters are connected to all 40 inputs
* Input signals are converted from binary to hex using encoders
* Two 4-bit segments are concatenated to form one byte using OR-gates
* Push buttons can be used to add credits for playing (not implemented yet)
### Output Section
* 6 shift registers are used to produce the 48 outputs of the board
### Adjusts
* The missing adjustment jacks of the pinball machine are replaced by pin headers on the PCB
* Adjustments can be made by setting a jumper at the desired positions (not implemented in code yet)
* Adjusts are read using parallel-in serial-out shift registers

## Physiology