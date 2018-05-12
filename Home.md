# Welcome to the ECE387Final wiki! 

***

This project's main goal was to get a "Simon Says" game working using Arduino Uno, LEDs, and a bluetooth HC-05 chip that goes with the Arduino. The end result is a game that works and works because a lot of research and trial and error was given to the HC-05 chip specifically. A video of the project working can be found in the files of the wiki or on [YouTube](https://www.youtube.com/watch?v=qEysZaQjqkA&feature=youtu.be)

How does the game work? Using an android device (phone, tablet, or laptop), the chip, bluetooth connection, and the Serial connectivity of the Arduino Uno is how. The Arduino has the code that runs the game, the phone acts as the controller to the game by picking the correct LED by sending in the correct response using Serial communication to the Arduino using the Bluetooth chip. 

In short, the Arduino picks a pattern using one of the five LEDs on the Arduino at a time and the phone then sends a (hopefully correct) response to the Arduino using Bluetooth in order to win the game.
![](https://raw.githubusercontent.com/nichola7/ECE387Final/master/20180511_223121.jpg)