The LiquidCrystal library allows the user to control LCD display what they want to the Hitachi HD44780 driver.

The LCD has a parallel interface, which means that the user has to manipulate several interface pins at once.

Here are some instruction of the Pins:

A Read/Write pin: select reading mode or writing mode

An Enable pin: enable writing to the register

8 data pins(D0-D7): Bits, the users used to write to a register when the user write. 

Vo: A display contrast pin, control the display contrast.

Power supply pins: +5 and GND. Power the LCD. 

LED Backlight pins: Turn on and off THE LED backlight.

Additionally, add a 10k potentiometer to the +5V and GND and connect to V0 used for output.

Connect D4 to D7 to the Arduino board. 
![Circuit](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)

After the user connect the circuit, next step is code.

First, the user should add the library to the code:

``
#include <LiquidCrystal.h>
``

Set six pins to the Arduino board.

``
LiquidCrystal lcd(rs,en,d4,d5,d6,d7);
``

In the setup step, set up the LCD's number of columns and rows.

Usually, we will begin print the number at col 16 and row 2.

``
lcd.begin(16,2);
``

There are two lines in the LCD screen, we will begin print message from the first line.

``
lcd.setCursor(0,1);
``

## How I use

After the distance is measured by the sensor. The LCD will show different message according to the condition.

I set three interval of distance for my first sensor. 

And two interval for my second sensor.