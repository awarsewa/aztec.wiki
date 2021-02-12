## Introduction
The missing control logic of the pinball machine was replaced by a microcontroller. For the many input signals the µC needs to process and the relays it needs to control, I designed a simple PCB. The program running on the µC is more or less a virtual copy of the original Williams® schematic diagram. In the following, you'll learn about all that and see what makes up the brain of the Frankenstein aztec machine. In [brain anatomy](https://github.com/awarsewa/aztec/wiki/Brain#Anatomy), the PCB is briefly introduced and its input and output mappings are given. In [brain physiology](https://github.com/awarsewa/aztec/wiki/Brain#Physiology), you can learn about the source code. Enjoy!

### Course Materials
[🍫 Brain schematics and PCB layout (KiCAD)](https://github.com/awarsewa/aztec/tree/main/kicad)

[🍫 AZTEC schematic diagram (links to ipdb.org)](https://www.ipdb.org/files/119/Williams_1976_Aztec_Schematic_Diagram_continuous.pdf)

[🍫 AZTEC instruction manual (links to ipdb.org)](https://www.ipdb.org/files/119/Williams_1976_Aztec_Instruction_Manual.pdf)

### Surgical Instruments
If you want to recreate the PCB for your own project and flash the software you'll need the following tools:

🍫 Soldering iron

🍫 AVR programmer (e. g. the [USBtinyISP](https://learn.adafruit.com/usbtinyisp) from adafruit industries)

🍫 [Atmel ICE](https://www.microchip.com/DevelopmentTools/ProductDetails/ATATMEL-ICE) (optional, but really *really* handy if you can afford it)

🍫 Your favorite IDE (e. g. Eclipse) and an installation of avr-gcc (you'll have to figure this out yourself)

🍫 Power supply (5 V)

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
* Input signals (TTL) are converted from binary to hex using encoders
* 16 inputs are converted into one 4-bit number each using OR gates
* Input pins of the µC are debounced using analog filters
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
| | 2 | TILT SWITCH FIELD | 0x90 | chill my friend, chill :cursing_face: |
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
| J14 | 1 | NO. 1, 2, 3 RESET | resets player score |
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
| | 3 | EXTRA BALL RELAY | you got an extraball :innocent: |
| | 4 | A_RELAY | the more letters of aztec you lite |
| | 5 | Z_RELAY | the more points you score on the playfield |
| | 6 | T_RELAY | for different stuff  |
| | 7 | E_RELAY | see whats written on the playfield |
| | 8 | C_RELAY | if you lite all letters you're probably the winner this round |
| J17 | 1 | BONUS GND | this controls the bonus lites |
| | 2 | BONUS 1 | its a bit annoying to explain |
| | 3 | BONUS 2 | but all you need to know |
| | 4 | BONUS 3 | is that it works :wink: |
| | 5 | BONUS 4 | ... |
| | 6 | BONUS 5 | explanation to come |
| | 7 | DOUBLE BONUS| you activated double bonus :drooling_face: |
| | 8 | BALL RELEASE| new ball, new luck :four_leaf_clover: |
| J18 | 1 | NUMBER MATCH GND | reserved for controlling the number match unit's lites|
| | 2 | NUMBER MATCH 1 | this is not implemented yet |
| | 3 | NUMBER MATCH 2 | it works just like for the bonus unit lites |
| | 4 | NUMBER MATCH 3 | ... |
| | 5 | NUMBER MATCH 4 |  |
| | 6 | NUMBER MATCH 5  | |
| | 7 | KNOCKER | ba-dum sound :loud_sound: on highscore |
| | 8 | SHOOTER COIL | propels the ball out of the shooter lane :bullettrain_front: |
| J19 | all | RESERVED | unused; reserved for chime box or other extras |

### Adjusts
* The missing adjustment jacks of the pinball machine are replaced by pin headers on the PCB
* Adjustments can be made by setting a jumper at the desired positions (not implemented in code yet)
* Adjusts are read using parallel-in serial-out shift register

## Physiology
In order to replace the missing functionality, the first idea was to connect the playfield and backbox switches that weren't wired to anything anymore to 5 V on the one side and to the input section of the PCB on the other. This way, the µC gets to know what's happening. To control playfield and backbox, it needs to drive both lites and relay coils. Since those run on 6 VAC and 24 VAC, respectively, they cannot be directly interfaced with the I/O board. I developed another small PCB for this purpose accomdating a relay that can be controlled using TTL signals (see [:corn: Musculature](https://github.com/awarsewa/aztec/wiki/Musculature) for details). 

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
   * Set if the switch currently sources power from the bottom power line (yellow)
* **Bit 5 - STAT: Status**
   * When this bit is set, the switch is closed for make/break switches and in its alternate state for make-break switches. When cleared, the switch is open (make/break) or in its default/inital state (make-break)

|TYPE3|TYPE2|TYPE1|TYPE0|Switch Type|
|:---:|:---:|:---:|:---:|:---|
|0|0|0|0| None (unused) |
|0|0|0|1| Break switch |
|0|0|1|0| Make switch |
|0|0|1|1| Make-break switch |
|0|1|0|0| Relay with output |
|0|1|0|1| Emulated relay |
|0|1|1|0| Trigger |
* **Bits 4..0 - TYPE3, TYPE2, TYPE1, TYPE0: Switch type**
   * The first four types are used for switches, the latter three are not
   * The **TYPE** part of the `info` byte acts as a header. It also appears in other data types (e. g. relays) and is used to discern between component types when going through the connections of a switch or relay (those are switch struct pointers that can be cast). It's a kind of pseudo object-oriented realization
   * Types 4 and 5 are used for relays and type 6 is for triggers (see below) that call/trigger a user-defined function when activated

The `info2` byte can be queried to know about the number of connections of a switch (maximum is nine):

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| | ALT3 | ALT2 | ALT1 | ALT0 | CON3 | CON2 | CON1 | CON0 |

* **Bits 7..4 - ALT3, ALT2, ALT1, ALT0: #Alternate connections**
   * The number of connections a make-break switch makes in its alternate state. Not used for make or break switches
* **Bits 3..0 - CON3, CON2, CON1, CON0: #Connections**
   * The number of connections the switch has with other components. For make-break switches, this is the number of connections in the default/inital state

The variable `holdCount` tells us how many connections to the power line the switch currently has. If `holdCount` is zero, the switch is not powered (PWR = 0). A switch's connections are stored as pointers in the `connected` array. The maximum number of connections we need to be able to provide is nine for aztec. To save memory, extra data types `mb1..8` with different length of the `connected` pointer array are also available.

### Relays 
Let's take a look at relays next. The following is the description of the "Z" relay taken straight out of the [Aztec instruction manual](https://www.ipdb.org/files/119/Williams_1976_Aztec_Instruction_Manual.pdf). 
<p align="center">
<img src="https://github.com/awarsewa/aztec/blob/main/docs/images/z_relay.png">
</p>
In a fully functional version of Aztec, the "Z" relay is activated when you hit the "Z" target. It features six switches (A..F). The upper two (E and F) are make-break (M & B) switches, switch C is a break switch (Normally Closed, N. C.) and the others are make switches (Normally Open, N. O.). On the right hand side next to the switches, the colors of the wires soldered to the switch terminals are listed. In the next column, the location of the switch on the schematic diagram is indicated (like in a hiking map). Finally, a short description of the switch's connections and/or functions is given, respectively. 

In our case the target is still there, but the relay is gone. This is the data type I came up with to emulate the relay behavior. It closely resembles that of the switches:
```C
typedef struct {
    uint8_t  info;
    uint8_t  info2;
    uint8_t holdCount;
    struct mb* switches[6];
} relay;
```
The `info` byte/register also appears in the switch data type. For relays it contains slightly different information:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| | NSW2 | NSW1 | NSW0 | STAT | TYPE3 | TYPE2 | TYPE1 | TYPE0 |
* **Bits 7..5 - NSW2, NSW1, NSW0: #Switches**
   * Number of switches on the relay bank (max. 6) or rather in the `switches` array.
* **Bit 4 - STAT: Relay status**
   * Set when the realy is switched on
* **Bits 3..0 - TYPE3, TYPE2, TYPE1, TYPE0: Switch type**
   * See the switch data type. This is used as header.

`info2` also conveys different information than in case of switches:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| | PIN3 | PIN2 | PIN1 | PIN0 | REG3 | REG2 | REG1 | REG0 |
* **Bits 7..4 - PIN3, PIN2, PIN1, PIN0: #Output pin**
   * The number of the output pin to set in the shift register given by **REG3..0** (i. e. the output that will be set to high when the relay is on)
* **Bits 3..0 - REG3, REG2, REG1, REG0: #Shift register**
   * Number of the shift register that needs to be written to, to set the output associated with this relay to high

A relay's `holdCount` is also slightly differnt:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| | OOGO | OOTL | CNT5 | CNT4 | CNT3 | CNT2 | CNT1 | CNT1 |
* **Bit 7 - OOGO: Off on Game Over**
   * When the game over relay is activated and this bit is set, the relay is automatically switched off.
* **Bit 6 - OOTL: #Off on Tilt**
   * On tilt and when this bit is set, the relay is automatically switched off.
* **Bits 5..0: CNT5, CNT4, CNT3, CNT2, CNT1, CNT0: Hold Count**
   * Same as `holdCount` for switches above

Since, according to the instruction manual, a relay has max. six relays on one bank, the `switches` array is limited to six switches. It can contain pointers to switches or triggers (also to other relays, but this is never done). This is the definition of the "Z"-relay from [:memo: src/Atzec_relays.c](https://github.com/awarsewa/aztec/blob/main/src/AZTEC_relays.c):
```C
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
The "Z" relay is an emulated relay, but it needs to control a number of lites on the playfield. Thus, it is a relay of type 4 - a relay with an output. In [:memo: include/relay.h](https://github.com/awarsewa/aztec/blob/main/include/relay.h), a few makros (e. g. RELAY_TYPE_REAL_COIL = 4) are defined to enhance readability. The output that will be set on activation of the relay is PIN5 on J16 (see the [Output Section](https://github.com/awarsewa/aztec/wiki/Brain#Output-Section)). The "Z"-relay is off on game over or tilt and its initial hold count is zero. It has six switches, which are defined directly above the relay definition. Note that the functionality of the E-switch is taken over by an actual relay, which is controlled by the output on J16. However, the functionality of the F-switch had to be realized by two separate switches, such that the emulated "Z"-relay still comes with six switches. Also note that `relay_dummy` is used as a placeholder whenever the switch connects to something in the schematic that has not yet been implemented but may well be implemented in the future (like the number match unit). Except for these, note that the "Z"-relay switches are connected exactly as indicated in the original schematic diagram. See [:memo: src/Atzec_relays.c](https://github.com/awarsewa/aztec/blob/main/src/AZTEC_relays.c) for all other emulated relays and their switches. They are simply virtual copies of the versions found in the schematic diagram and the instruction manual. It was a lot of work, but it paid off.

### Triggers
Triggers are used in conjunction with the score motor or units like the player unit and the ball count unit. When activated, they call a function defined for the associated unit (e.g. `playerUnitStepUpTriggerFunc()` or `playerUnitResetTriggerFunc()`). This is helpful, since the functionality of such a unit cannot be emulated using switches alone. To learn more about units, see [Units](https://github.com/awarsewa/aztec/wiki/Brain#Units) below. A trigger is defined as follows:
```C
typedef struct {
    uint8_t info;
    void (*triggerFunc)(uint8_t);
} trigger;
```
The `info` byte is identical to the one for switches (its **PWR** information is not used though). A trigger doesn't need a hold count since it's always on a relay bank, so it's activated/deactivated along with the relay (see the definition of relays above). 

### Event Processing
The entry point for event processing is `main()`, where the three input sources are continuously polled for changes. When one of the group select (GS) pins of the encoders changes state, the microcontroller's **PIND0**, **PIND1** or **PIND2** (GS1, GS2 and GS3) is set or cleared, which indicates that something happened. After some prior debouncing opeartions and deciding whether it's the end of an event or the beginning of a new one, the funciton `processEvent()` is called with the event code and a flag indicating the start or end of an event. The event code is read from **PINA** or **PINC**. 

In `processEvent()`, it is determined, which of the virtual switches needs to be closed or opened according to the event code. A call to `switchOn()` or `switchOff()` with a pointer to the identified switch follows. These functions are defined in [:memo: src/relay.c](https://github.com/awarsewa/aztec/blob/main/src/relay.c) and are the core of the emulation. First, the `info` byte is read from the switch pointer to determine the component type. Then, the state of the switch or relay is changed (i. e. it is powered on or off). When relays with associated output pin are activated, the output is set to high by writing to the relay's shift register. 

In case a swich that sources power is opened or closed, its connections to other components are traced and connected components are also powered on or off. This is done by calling either `switchTraceOn()` or `switchTraceOff()` and can result in mutiple recursive calls, until the event is fully processed. This way, the original logic can be emulated by simply defining the connections between switches and relays. In a few cases, an original switch had to be realized by two virtual ones since the tracing happens only one-way and is not physically (or electrically) correct.

### Units
While the original player unit and credit unit are still whole and working, all of the other units are gone. A unit is basically a rotating disk with so called *wipers* that connect to different terminals. The disk rotation can be controlled by relays. One of the less complex ones is the ball count unit shown below, which keeps track of the number of balls played. Its description from the [:memo: Atzec instruction manual](https://www.ipdb.org/files/119/Williams_1976_Aztec_Instruction_Manual.pdf) is shown below:

<p align="center">
   <img src="https://github.com/awarsewa/aztec/blob/main/docs/images/ball_count_unit.png">
</p>

The bonus unit controls the *ball in play* lites and is also responsible for ending the game after the last player lost her/his last ball. For emulating its functionality, the ball count unit's *step up* and *reset* coils are replaced with virtual copies whose only job is calling a routine on activation with the help of triggers. Here's the *step up relay* and its trigger (see [:memo: ball_count_unit.c](https://github.com/awarsewa/aztec/blob/main/src/ball_count_unit.c)):

```C
trigger ballCountUnitStepUpTrigger = { SWITCH_TYPE_TRIGGER | TRIGGER_STATE_OFF, &ballCountUnitStepUpTriggerFunc };
struct mb1 sw_relayBallCountUnitStepUpA = { SWITCH_TYPE_MAKE | SWITCH_STATE_OPEN | SWITCH_POWERED, 
                                          { toSwitchPtr(&ballCountUnitStepUpTrigger) } };

relay1 relay_ballCountUnitStepUp = {
    RELAY_TYPE_SIMULATED | RELAY_STATE_OFF | (1 << RELAY_INDEX_SWITCHES),
    (0 << RELAY_INDEX_REGISTER) | (0 << RELAY_INDEX_PIN),
    0,
    {
        toSwitchPtr(&sw_relayBallCountUnitStepUpA)
    }
};
```
The same is done for the *ball count unit reset relay*. In the *step up* and *reset* funcitons, the lites are controlled and the game over relay is activated when due. A global (within the scope of [:memo: ball_count_unit.c](https://github.com/awarsewa/aztec/blob/main/src/ball_count_unit.c)) counter variable is used for keeping track of the disk position. The other units are emulated accordingly. The following units were also partially or fully replaced by software:
* Coin unit
* Bonus unit
* Player unit
* Credit unit

While the latter two are still intact, their former connections to switches in the cabinet now need to interface with virtual switches, so a software version of the units was also required. The *number match unit* is also missing and still needs to be replaced by a virtual one. I'll get to that when I'm in the mood. It's not indespensable for an enjoyable Aztec experience, however.

### Score Motor
The score motor is responsible for the pinball machine's timing. It executes sequences like the reset cycle, adding credits or accounting bonus. Here's an excerpt of the score motor's description from the [:memo: Aztec schematic diagram](https://www.ipdb.org/files/119/Williams_1976_Aztec_Schematic_Diagram_continuous.pdf):
<p align="center">
  <img src="https://github.com/awarsewa/aztec/blob/main/docs/images/score_motor.png">
</p>

Aztec's score motor has five regular *cams* (two are shown above) and two *impulse cams*. The former open or close switches once per half cycle and the latter five times per half cycle (this is used for giving you 5x1000 pts. for example). Since the score motor is all about timing, it is realized as a timer on the AVR in [:memo: src/score_motor.c](https://github.com/awarsewa/aztec/blob/main/src/score_motor.c):

```C
ISR(TIMER1_COMPA_vect)
{
    ATOMIC_BLOCK(ATOMIC_FORCEON){
        if(motorFlag)
            return;
        
        motorFlag = 1;
        TIFR1 |= (1 << OCF1A);
    }
}
```

This timer simply sets the global `motorFlag`. In the main loop (see [:memo:src/main.c](https://github.com/awarsewa/aztec/blob/main/src/main.c)), the flag is continously polled and when set, is cleared after a call to `scoreMotorTurn()`. The latter routing is again defined in [:memo:src/score_motor.c](https://github.com/awarsewa/aztec/blob/main/src/score_motor.c) and advances a static variable called `motorDiskPos` by one after switching on/off the relay associated with the cam at the current disk position. The motor itself is defined as a struct containig relays associated with the cams in [:memo:include/score_motor.h](https://github.com/awarsewa/aztec/blob/main/include/score_motor.h):

```C
struct motor {
    relay1 motor;
    relay4 CAM_index;
    relay5 CAM_1;
    relay4 CAM_2;
    relay4 CAM_3;
    relay5 CAM_4;
    relay2 CAM_5;
    relay3 impulse;
};
```

The `motor` relay activates a trigger when switched on (see [:memo:src/score_motor.c](https://github.com/awarsewa/aztec/blob/main/src/score_motor.c)):

```C
trigger scoreMotorTrigger = { SWITCH_TYPE_TRIGGER | TRIGGER_STATE_OFF, &scoreMotorTriggerFunc };

void scoreMotorTriggerFunc(uint8_t state){
    if(state == TRIGGER_STATE_ON){
        scoreMotorStart();
    } else {
        scoreMotorStop();
    }
}
```

The functions `scoreMotorStart()` and `scoreMotorStop()` are actually macros defined in [:memo:include/score_motor.h](https://github.com/awarsewa/aztec/blob/main/include/score_motor.h):

```C
#define MOTOR_STEP_TIME 	520

#define scoreMotorStart()       TCCR1B = (1 << WGM12) | (1 << CS12) | (1 << CS10)
#define scoreMotorStop()        TCCR1B = 0; TCNT1 = 0
```

Note that you can adjust the motor speed by modifying `MOTOR_STEP_TIME`. This affects the timer settings in `init_hardware()` in [:memo:main.c](https://github.com/awarsewa/aztec/blob/main/src/main.c). Motor cam associated relays and their switches are defined in [:memo:src/score_motor.c](https://github.com/awarsewa/aztec/blob/main/src/score_motor.c). For debugging it is advisable to increase motor step time, so that you can keep up with what`s happening. That's all I have to say about the score motor for now.

### Adjustment Jacks
Missing adjustment jacks are replaced by pin headers on the PCB, as already mentioned above. Since I can easily change the machine settings in software, I was too lazy to actually implement reading out the pin headers on startup so far. I'll post an update here, as soon as I get to that.