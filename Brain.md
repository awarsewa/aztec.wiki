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
* Input signals (TTL) are converted from binary to hex using encoders
* 16 inputs are converted into one 4-bit number each using OR gates
* Push buttons can be used to add credits for playing (not implemented yet)
* Current input mapping (see also [:memo: include/conf_aztec.h](https://github.com/awarsewa/aztec/blob/main/include/conf_aztec.h)):

| Terminal | Pin | Signal name | µC PINA | This is what happened |
|:----:|:----:|:----|:----:|:----|
| J4 | 1 | L. LANE ROLLOVER | 0x08 | |
| | 2 | L. TOP TARGET | 0x09 | |
| | 3 | L. TOP ROLL OVER | 0x0A | |
| | 4 | L. & R. TOP ROLL OVER BUTTON | 0x0B | hitting left or right button has the same effect |
| | 5 | CENTER TOP ROLL OVER | 0x0C |  this lites A target.. just in case you wondered |
| | 6 | CENTER TOP ROLL OVER BUTTON | 0x0D |  |
| | 7 | R. TOP ROLL OVER | 0x0E | |
| | 8 | R. JET BUMPER | 0x0F | |
| J5 | 1 | L. BOT. ROLL OVER (INSIDE) | 0x00 | ball is on the lane to left flipper |
| | 2 | L. BOT. ROLL OVER (OUTSIDE) | 0x01 | ball is out :unamused: |
| | 3 | E TARGET | 0x02 | |
| | 4 | Z TARGET | 0x03 | |
| | 5 | SPINNER | 0x04 | wheee :smile: |
| | 6 | L. JET BUMPER | 0x05 | |
| | 7 | CENTER TARGET | 0x06 | |
| | 8 | CENTER JET BUMPER | 0x07 | |
| J6 | 1 | OUTHOLE SWITCH | 0x80 | you just lost the ball :angry: |
| | 2 | TILT SWITCH FIELD | 0x90 | chill man, chill :cursing_face: |
| | 3 | R. BOT. ROLL OVER (INSIDE) | 0xA0 | ball is on the lane to right flipper |
| | 4 | R. BOT. ROLL OVER (OUTSIDE) | 0xB0 | it has gone out on the right :weary: |
| | 5 | C_TARGET | 0xC0 | |
| | 6 | T_TARGET | 0xD0 | |
| | 7 | SHOOTER SWITCH | 0xE0 | |
| | 8 | CREDIT BUTTON | 0xF0 | lets play :partying_face: |
| J7 | 1 | N.C.| 0x00 | |
| | 2 | NUMBER MATCH S. U. | 0x10 | you earned 10 points :upside_down_face: and this triggers change relay |
| | 3 | HIGHSCORE / EXTRABALL | 0x20 | when you played really well and earned an extraball :star_struck: |
| | 4 | TILT SWITCH CASE | 0x30 | don't rage :rage: it's just a game |
| | 5 | N.C.  | 0x40 |  |
| | 6 | SWITCH 5 CT | 0x50 | yay, cash :dollar: |
| | 7 | SWITCH 10 CT | 0x60 | more cash, more cash :money_with_wings: |
| | 8 | SWITCH 25 CT | 0x70 | lotsalotsa cash :moneybag: |
* Terminal J8 maps to PINC0...3 and is used for detecting permanent machine states

### Output Section
* 6 shift registers are used to produce the 48 outputs of the board
* Current output mapping (see also [:memo: include/conf_aztec.h](https://github.com/awarsewa/aztec/blob/main/include/conf_aztec.h)):

| Terminal | Pin | Signal Name | This is what happens |
|:----:|:----:|:----|:----|
| J14 | 1 | NO. 1 2 3 RESET | resets player score |
| | 2 | RELAY 100 PTS. | gives you 100 pts. |
| | 3 | RELAY 1000 PTS. | this one 1000 pts. |
| | 4 | RELAY 10000 PTS. | and this one 10000 :open_mouth: |
| | 5 | PLAYER STEP UP | next player's turn  |
| | 6 | PLAYER RESET | first player's turn or reset |
| | 7 | CREDIT STEP UP | when you insert some cash |
| | 8 | CREDIT RESET | when you make use of that cash |
| J15 | 1 | BALL IN PLAY 5 | this is your last ball (in a 5 ball game) |
| | 2 | BALL IN PLAY 4 | one more to go after this |
| | 3 | BALL IN PLAY 3 | this is your last ball (in a 3 ball game) |
| | 4 | BALL IN PLAY 1 / 2 | when low, it's player 1's turn, else player 2's |
| | 5 | CAN PLAY 4 | you sacrificed lots of cash and can play with 3 pals |
| | 6 | CAN PLAY 3  | playing with 2 of your buddies |
| | 7 | CAN PLAY 1 / 2 | competing with one of your mates or playing on your own |
| | 8 | GAME OVER | last ball just went out of your reach, you lose :sob: |
| J16 | 1 | SETUP RELAY | you got a lot of bonus and are close to getting extraball |
| | 2 | CHANGE RELAY | stuff on the playfield changes |
| | 3 | EXTRA BALL RELAY | you got an extrabell :innocent: |
| | 4 | A_RELAY | the more letters of aztec you lite |
| | 5 | Z_RELAY | the more points you score on the playfield |
| | 6 | T_RELAY | for different stuff  |
| | 7 | E_RELAY | see whats written on the playfield |
| | 8 | C_RELAY | if you lite all letters you're probably the winner this round |
| J16 | 1 | BONUS GND | this controls the bonus lites |
| | 2 | BONUS 1 | its a bit annoying to explain |
| | 3 | BONUS 2 | but all you need to know |
| | 4 | BONUS 3 | is that it works :wink: |
| | 5 | BONUS 4 | ... |
| | 6 | BONUS 5 | explanation to come |
| | 7 | DOUBLE BONUS| you activated double bonus :drooling_face: |
| | 8 | BALL RELEASE| new ball, new luck :four_leaf_clover: |
| J17 | 1 | NUMBER MATCH GND | reserved for controlling the number match unit's lites|
| | 2 | NUMBER MATCH 1 | this is not implemented yet |
| | 3 | NUMBER MATCH 2 | it works just like for the bonus unit lites |
| | 4 | NUMBER MATCH 3 | ... |
| | 5 | NUMBER MATCH 4 |  |
| | 6 | NUMBER MATCH 5  | |
| | 7 | KNOCKER | makes a nice annoying sound :loud_sound: (not implemented) |
| | 8 | SHOOTER COIL | propels the ball out of the shooter lane :bullettrain_front: |

### Adjusts
* The missing adjustment jacks of the pinball machine are replaced by pin headers on the PCB
* Adjustments can be made by setting a jumper at the desired positions (not implemented in code yet)
* Adjusts are read using parallel-in serial-out shift register

## Physiology
In order to replace the missing functionality, the first idea was to connect the playfield and backbox switches that weren't wired to anything anymore to 5 V on the one side and to the input section of the PCB on the other. This way, the µC gets to know what's happening. To control playfield and backbox, it needs to drive both lites and relay coils. Since those run on 6 VAC and 24 VAC, respectively, they cannot be directly interfaced with the I/O board. I developed another small PCB for this purpose accomdating a relay that can be controlled using TTL signals (see [Musculature]() for details). 

With these preparations completed, a program that emulates aztec's missing electromechanical logic had to be written next.
The most straightforward way would have been to use a bunch of `if ... else` clauses to process each event. However, this would have turned into a huge mess. When you hit a target on the playfield, the number of points you get depends a lot on what has already been activated. When the ball goes out, a complex timed sequence of operations needs to be executed. Your bonus needs to be accounted, it needs to be determined whether its the next player's turn, your turn again or game over and many things more. The way they did it without solid state logic is impressive. And quite beautiful. Why not just copy that?

Luckily, the original schematic diagram in combination with the instruction manual contain all the information we need to write a software clone of the missing logic. The basic idea was to create a datatype for each component type in the schematic. For each component, its connections to other components need to be known and some state information needs to be saved. When one of the virtual switches changes state (e. g. it closes if a target is hit), we can simply trace its connections to see what happens. If we do it right, the emulated logic will behave exactly the same as the original one and there is no need for a lot of nested `if ... else` clauses. So how many different components are there? 

<p align="center">
<img src="https://github.com/awarsewa/aztec/blob/main/docs/images/schematic_symbols.png">
</p>

If we ignore the [score motor]() for now, we can discern switches, (relay) coils and functional units (e. g. the ball count unit). Let's begin with switches. 

### Switches
Switches come in three different types: make, break and make-break (from left to right). In the schematic diagram, the default or initial state of make-break switches is shown. The name next to a switch tells you whether it is controlled by a relay, unit or something else (e. g. the ball in case of a playfield target). Encircled switches are operated by the score motor's cams and can be of any of the three types. I decided to create a single data type for switches that encompasses all subtypes (see [:memo: include/relay.h](https://github.com/awarsewa/aztec/blob/main/include/relay.h)):
```C
struct mb {
    uint8_t info;
    uint8_t info2;
    uint8_t holdCount;
    struct mb* connected[9];
};
```
The `mb` stands for _make-break_. The `info` byte is like a µC register that contains the follwing information:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| | - | - | PWR | STAT | TYPE3 | TYPE2 | TYPE1 | TYPE0 |
* **Bits 7..6 - Res: Reserved Bits**
* **Bit 4 - PWR: Powered**
   * Set if the switch currently sources power from the bottom power line (yellow).
* **Bit 5 - STAT: Status**
   * When this bit is set, the switch is closed for make/break switches and in its alternate state for make-break switches. When cleared, the switch is open (make/break) or in its default/inital state (make-break).

|TYPE3|TYPE2|TYPE1|TYPE0|Switch Type|
|:---:|:---:|:---:|:---:|:---|
|0|0|0|0| None (unused) |
|0|0|0|1| Break switch |
|0|0|1|0| Make switch |
|0|0|1|1| Make-break switch |
|0|1|0|0| An interfaced relay/coil |
|0|1|0|1| Emulated relay |
|0|1|1|0| Trigger |
* **Bits 4..0 - TYPE3, TYPE2, TYPE1, TYPE0: Switch type**
   * The first four types are used for switches, the latter three are not.
   * The `info` byte acts as a header. It also appears in other data types (e. g. relays) and is used to discern between component types when going through the connections of a switch or relay (those are switch struct pointers that can be cast). It's a kind of pseudo object-oriented realization.
   * Thus, types 4 and 5 are used for relays and type 6 is used for triggers (see below) that call/trigger a user-defined function when activated.  

The `info2` byte can be queried to know about the number of connections of a switch (maximum is nine):

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| | ALT3 | ALT2 | ALT1 | ALT0 | CON3 | CON2 | CON1 | CON0 |

* **Bits 7..4 - ALT3, ALT2, ALT1, ALT0: #Alternate connections**
   * The number of connections a make-break switch makes in its alternate state. Not used for make or break switches.
* **Bits 3..0 - CON3, CON2, CON1, CON0: #Connections**
   * The number of connections the switch has with other components. For make-break switches, this is the number of connections in the default/inital state

The variable `holdCount` tells us how many connections to the power line the switch currently has. If `holdCount` is zero, the switch is not powered (PWR = 0). A switch's connections are stored as pointers in the `connected` array. The maximum number of connections we need to be able to provide is nine for aztec. To save memory, extra data types `mb1..8` with different length of the `connected` pointer array are also available.

### Triggers
```C
typedef struct {
    uint8_t info;
    void (*triggerFunc)(uint8_t);
} trigger;
```

### Relays 
Let's take a look at relays next. The following is the description of the "Z" relay taken straight out of the [Aztec instruction manual](https://www.ipdb.org/files/119/Williams_1976_Aztec_Instruction_Manual.pdf). 
<p align="center">
<img src="https://github.com/awarsewa/aztec/blob/main/docs/images/z_relay.png">
</p>
As you can see, in a fully functional version of Aztec, the "Z" relay is activated when you hit the "Z" target. It features six switches (A..F). The upper two (E and F) are make-break (M & B), switch C is a break switch (Normally Closed, N. C.) and the others are make switches (Normally Open, N. O.). On the right hand side next to the switches, the colors of the wires soldered to the switch terminals are listed. In the next column, the location of the switch on the schematic diagram is indicated (like in a hiking map). Finally, a short description of the switch's connections and/or functions is given, respectively. 

In our case the target is still there, but the relay is gone. This is the data type I came up with to emulate the relay behavior. It closely resembles that of the switches:
```C
typedef struct {
    uint8_t  info;
    uint8_t  info2;
    uint8_t holdCount;
    struct mb* switches[6];
} relay;
```
The `info` byte is exactly the same as above. The bits **PWR** and **STAT** yield the same information for relays most of the time. However, on game over or tilt, a relay's connection to the upper power line (see schematic diagram) is interrupted, such that when **PWR** is set, this only means that the relay is connected to the lower (yellow) power line. 

```C
struct mb2 sw_targetZ = { SWITCH_TYPE_MAKE | SWITCH_STATE_OPEN | SWITCH_POWERED, 2, 1, 
                        { toSwitchPtr(&relay_Z), toSwitchPtr(&relay_1000Pt) } };
struct mb1 sw_relayZA = { SWITCH_TYPE_MAKE | SWITCH_STATE_OPEN | SWITCH_POWERED, 1, 1, 
                        { toSwitchPtr(&relay_Z) } };
struct mb3 sw_relayZB = { SWITCH_TYPE_MAKE | SWITCH_STATE_OPEN | SWITCH_NOT_POWERED, 3, 0,
                        { toSwitchPtr(&relay_dummy), toSwitchPtr(&relay_dummy), toSwitchPtr(&sw_relayEB) } };
struct mb2 sw_relayZC = { SWITCH_TYPE_MAKE | SWITCH_STATE_OPEN | SWITCH_NOT_POWERED, 2, 0,
                        { toSwitchPtr(&sw_relayCenterTargetB), toSwitchPtr(&sw_relayShooterC) } };
struct mb1 sw_relayZD = { SWITCH_TYPE_BREAK | SWITCH_STATE_CLOSED | SWITCH_NOT_POWERED, 1, 0, 
                        { toSwitchPtr(&sw_relayTD) } };
struct mb2 sw_relayZF = { SWITCH_TYPE_BREAK | SWITCH_STATE_CLOSED | SWITCH_NOT_POWERED, 2, 0,
                        { toSwitchPtr(&sw_relayShooterF), toSwitchPtr(&relay_dummy) } };
struct mb2 sw_relayZF2 = { SWITCH_TYPE_MAKE | SWITCH_STATE_OPEN | SWITCH_POWERED, 2, 1,
                         { toSwitchPtr(&sw_relayShooterF), toSwitchPtr(&sw_leftLaneRollOver2) } };

relay relay_Z = {
    RELAY_TYPE_REAL_COIL | RELAY_STATE_OFF | (6 << RELAY_INDEX_SWITCHES),
    (2 << RELAY_INDEX_REGISTER) | (Z_RELAY << RELAY_INDEX_PIN),
    0 + RELAY_OFF_ON_TILT + RELAY_OFF_ON_GAME_OVER,
    {
        toSwitchPtr(&sw_relayZA),
        toSwitchPtr(&sw_relayZB),
        toSwitchPtr(&sw_relayZC),
        toSwitchPtr(&sw_relayZD),
        toSwitchPtr(&sw_relayZF),
        toSwitchPtr(&sw_relayZF2)
    }
};
```



### Event Processing

### Functional Units

### Score Motor

### Adjustment Jacks