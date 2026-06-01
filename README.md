# Arduino_Spaceship_Control_Interface
An Arduino project that controls LEDs based on a button input — simulating a spaceship control panel.

📋 Description
This program reads a button state and switches between green and red blinking LEDs accordingly.

🔌 Pin Configuration
PinModeDescription2INPUTButton3OUTPUTGreen LED4OUTPUTRed LED 15OUTPUTRed LED 2

⚙️ How It Works
Button NOT pressed (LOW): Green LED turns ON, both Red LEDs stay OFF
Button PRESSED (HIGH): Red LEDs alternate blinking every 250ms (Red 2 → Red 1 → repeat)

🛠️ Requirements
Arduino Uno (or compatible board)
1x Push button
1x Green LED
2x Red LEDs
Resistors (220Ω recommended for each LED)
Jumper wires + Breadboard
