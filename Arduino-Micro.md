# Overview
The Micro is a microcontroller board based on the ATmega32U4 (datasheet), developed in conjunction with Adafruit. It has 20 digital input/output pins (of which 7 can be used as PWM outputs and 12 as analog inputs), a 16 MHz crystal oscillator, a micro USB connection, an ICSP header, and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a micro USB cable to get started. It has a form factor that enables it to be easily placed on a breadboard.
## Why Arduino Micro in this project?
ATmega32U4 chip will allow library of Mouse.h which is the simplest way to make PC recgnoize arduio as mouse. Also, Arduino micro is very small.
### code allowed by micro
#include Mouse.h;

//library which allow PC to trade board as mouse

Mouse.click();

//generate clicks, change the parameter will decide if the click is right click or left click. default is left click.

Mouse.move(x,y);

//move the cursor
