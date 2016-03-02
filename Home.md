Welcome to the TM4C123_Watch wiki!

I have created digital watch with analog display by using Tiva C-series TM4C123GH6PM cortex-M4 microcontroller and Nokia 5110 LCD. It shows timing on analog dial as well as in digital format(HH:MM:SS). The display can be selected by user by pressing a button. Following are the pin-connection with LCD and push-button. 
// Blue Nokia 5110
// ---------------
// Signal        (Nokia 5110) LaunchPad pin
// Reset         (RST, pin 1) connected to PA7
// SSI0Fss       (CE,  pin 2) connected to PA3
// Data/Command  (DC,  pin 3) connected to PA6
// SSI0Tx        (Din, pin 4) connected to PA5
// SSI0Clk       (Clk, pin 5) connected to PA2
// 3.3V          (Vcc, pin 6) power
// back light    (BL,  pin 7) ground
// Ground        (Gnd, pin 8) ground

// Push-button   (PB6) 

On power-on, the LCD will show analog dial with Hour, minute and second hand which gives a feeling of normal analog watch. By pressing a push-button once, the digital display will be shown on LCD with (HH:MM:SS) format. ![](https://cloud.githubusercontent.com/assets/17572062/13461922/a976552c-e0aa-11e5-954a-d58678220737.png)

The project was created in Keilv5. The dependencies are "startup.s" and "device header file". Everything is mentioned in main.c. If you have configured your project with device "TM4C123Gh6PM"  and core and startup files are selected than by simply adding all the uploaded files in your project will run. As of now clock starts from 00 hours but if you want any specific time than "hours", "minutes" and "second" global variables needs to be initialize with specific value. 

Any suggestion related to this projects will be appreciated. 