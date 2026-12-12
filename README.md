# SourDoughMaker_v21
Arduino code to automatically press buttons on a bread machine to extend the knead, 
proof and baking time for making Sourdough. 

Check your bread machine to confirm how the buttons are wired. There can be only two button wiring mnethods: A or B. See below.

Button Wiring Method A. For bread machines that have buttons that follows the TTL signal level 5V for open, 0V for ground, 
Connect the corresponding GPIO pins from the ESP8266 to the 3V input pins of a 3V to 5V TTL level shifter, e.g. SN74HCT245N.
Then connect wires from the 5V output pins of the TTL level shifter to the button pins on the bread machine's circuit board.
Need to connect wires to all the buttons on the bread machine 
Other off-the shelf CMOS based level-shifter may not work. 
Only SN74HCT245N detects the low voltage of ESP8266 nd respond fast enough that works.

Button Wiring Method B. For bread machines that do not follow  the TTL signal level 5V for open, 0V for ground, and uses other complex seriesed scanning,
Connect the corresponding GPIO pins from the ESP8266 to a Relay module board that accepts 3V (0V or low to represnet closing the relay).
Then connect wires from the relay's NO pins (normal open) pins to the two pins of each buttojn on the bread machine's circuit board.
If your bread machine operaates in 5V logic (which mostly does) Need a 
level shifter SN74HCT245N to convert 3V from ESP8266 to the 5V used in most logic boards of the bred machine. 

Check how the button pressing sequence on your bread machine to represent the following actions:
1. Knead
2. Degas
3. Hot Proof
4. Cold Proof
5. Bake
6. Menu
7. Bake Colour
8. Weight.
9. Minus.
    
Then adjust the corresponding constants and the codes in the 
startInstructionSequence and the endInstructionSequence on how these buttons are pressed.
