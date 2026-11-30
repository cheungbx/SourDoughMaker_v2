# SourDoughMaker_big
Sourdough maker using ESP8266 to press buttons on a bread machine to extend the knead, proof and baking time for making  Sourdough.
Need to connect wires to the Gnd, 5V and all the buttons on the bread machine to allow ESP8266 to control the buttons.
Need an level shifter SN74HCT245N  to convert 3V from ESP8266 to the 5V used in most logic boards of the bred machine. 
Other off-the shelf CMOS based level-shifter may not work. Only  SN74HCT245N  detects the low voltage of ESP8266 nd respond fast enough that works.
