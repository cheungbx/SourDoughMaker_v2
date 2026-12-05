# SourDoughMaker_v2
Arduino code to automatically press buttons on a bread machine to extend the knead, proof and baking time for making  Sourdough.
Need to connect wires to the Gnd, 5V and all the buttons on the bread machine to allow ESP8266 to control the buttons.
If your bread machine do not have simple buttons logics, i.e. one leg of button on ground, the other leg tie to 5V for not pressed, and ground for pressed, then it will require the Solid State Relay board to close or open the button, insted of just using the microcontroller to set the pin to low or high.
If your bread machine operaates in 5V logic (which mostly does) Need an level shifter SN74HCT245N  to convert 3V from ESP8266 to the 5V used in most logic boards of the bred machine. 
Other off-the shelf CMOS based level-shifter may not work. Only  SN74HCT245N  detects the low voltage of ESP8266 nd respond fast enough that works.
