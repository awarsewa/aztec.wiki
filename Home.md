![](https://github.com/awarsewa/aztec/blob/main/docs/images/aztec_header.png)

## Introduction
This wiki is about replacing the missing insides of a 1976 Williams® Aztec pinball machine with a microcontroller and small and cheap, custom-built relay PCBs. Primarily, this is a documentation intended for myself, in case I want to modifiy or extend the functionality of the machine in the future. However, it is also intended for anyone seeking inspiration for a similar project. You're free to use everything available in this repository for your own purposes.

## The Machine
Check out Aztec on the [🍫 Internet Pinball Machine Database](https://www.ipdb.org/machine.cgi?gid=119), where you can find the original schematics, the instruction manual and a collection of images. Here's an image of the cabinet's insides of my machine in its current state:

<p align="center">
   <img src="https://github.com/awarsewa/aztec/blob/main/docs/images/aztec_insides.jpg" width="300">
</p>

It's a mess, I'm sorry. It's working though and except for some minor glitches, you can play the machine. Feels like it's supposed to. Note that I haven't replaced the coin slots, the tilt mechanisms and the chime box yet. 

As you can see, the original power supply, relays and the score motor are gone. Instead, a red PCB is visible, which is connected to numerous little PCBs below the playfield and in the back of the cabinet. The rest of this wiki is about these replacement "organs". 

## The Project
With the inside of the cabinet mostly empty, Aztec needed a new heart, a new brain and some new musculature. Learn about the transplants here:
* [:corn: Heart](https://github.com/awarsewa/aztec/wiki/Heart)
   * The new power supply
* [:corn: Brain](https://github.com/awarsewa/aztec/wiki/Brain)
   * The red main PCB and the software running on it
* [:corn: Musculature](https://github.com/awarsewa/aztec/wiki/Musculature)
   * The small PCBs and their connection to the main one