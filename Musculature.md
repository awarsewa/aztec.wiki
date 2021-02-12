## Introduction
For controlling the playfield and the backbox from the microcontroller, I'm using cheap small relays that are soldered to custom-made PCBs. They can control both lites and original Williams® relay coils or their replacements and don't take up much space. In the following, the PCB and its schematic diagram are presented, including the connection of the relays to the main PCB's output section (see [:corn: Brain](https://github.com/awarsewa/aztec/wiki/Brain)). I ordered 50 of these little boards with 37 of them currently installed in my Aztec machine. 

## Anatomy
Here's a KiCAD rendering of the relay board:
<p align="center">
   <img src="https://github.com/awarsewa/aztec/blob/main/docs/images/relay_pcb.png" width=400>
</p>
There's not much to see. Just a relay controlled by an optocoupler and a transistor and some protection devices. For details, see the following schematic:
<p align="center">
   <img src="https://github.com/awarsewa/aztec/blob/main/docs/images/relay_sch.png" width=600>
</p>

The DC supply for the control circuit and the AC input need to be connected to the **INPUT** terminal.
At the **POWER** terminal, you can connect either a 24 VAC coil or some 6 VAC lites. The output that is active when the relay is off (**AC_OUT_OFF**) is only used when controlling lites. When controlling a coil, the other power line needs to be connected to **AC_N1** so that the varistor can provide protection against overvoltage. The **AC_N2**-terminal can be used for daisy chaining.

### Connections
Playfield relays:

|#|Output|Name|
|:---:|:---:|:---|
|1|J17-8|Ball release|
|2|J17-1|Bonus lamps GND|
|3|J17-7|Double bonus|
|4|J17-6|Bonus 50.000 & 45.000 lamp|
|5|J17-2|Bonus 5.000 & 10.000 lamp|
|6|J17-3|Bonus 15.000 & 20.000 lamp|
|7|J17-4|Bonus 25.000 & 30.000 lamp|
|8|J17-5|Bonus 35.000 & 40.000 lamp|
|9|J18-8|Shooter coil|
|10|J16-8|C relay|
|11|J16-7|E relay|
|12|J16-6|T relay|
|13|J16-5|Z relay|
|14|J16-4|A relay|
|15|J16-1|Setup relay|
|16|J16-2|Change relay #1|
|17|J16-2|Change relay #2|
|18|J16-3|Extraball lite|
|19|J16-6|T relay #2 (double bonus lites)|

Backbox relays:

|#|Output|Name|
|:---:|:---:|:---|
|20|J15-8|Game over
|21|J15-7|Can play lite 1 & 2
|22|J15-6|Can play lite 3
|23|J15-5|Can play lite 4
|24|J15-4|Ball in play lite 1 & 2
|25|J15-3|Ball in play lite 3
|26|J15-2|Ball in play lite 4
|27|J15-1|Ball in play lite 5
|28|J14-1|No. 1,2,3 reset  
|29|J14-1|No. 1,2,3 reset
|30|J14-2|100 pts. relay 
|31|J14-3|1000 pts. relay
|32|J14-4|10000 pts. relay
|33|J14-5|Player unit step up
|34|J14-6|Player unit reset
|35|J14-7|Credit unit step up
|36|J14-8|Credit unit reset 
|37|J18-7|Knocker coil

