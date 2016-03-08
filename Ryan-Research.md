#Ryan McIver Research

##The Lock and Keys

###The Keys

![The Key](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/4d418cd76cfb78952c062938b0f086c83d115408/Key1.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/4d418cd76cfb78952c062938b0f086c83d115408/Key1.png)

![Key Circuit](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/a2df624a6711b41ca7ba87d1d7576a44f3a59d28/1.png)

###The Lock

![Lock](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/84d5b9dd72531f04e65850b18c5a40754aad1268/lock.png)

![Lock Circuit](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/84d5b9dd72531f04e65850b18c5a40754aad1268/lockcircuit.png)

•	The circuit on the left is for the left keyhole, and the circuit on the right is for the right keyhole.

•	2 analog pins are required from the PIC.

###Inputs and Outputs

![InputsandOutputs](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/84d5b9dd72531f04e65850b18c5a40754aad1268/keydata.PNG)

###Explaination

From my research, I chose the key design to be based off of a simple voltage divider circuit. The keys and locks will be 3D printed and will include their respective resistor values. From each key hole on the lock is a wire that is connected to an analog input pin on the PIC. When a key is inserted into either lock, the respective "switch" in the key schematic is closed. This allows the analog input pin of the PIC to sense the analog voltage that relates to the appropriate key. However, if a key is not inserted into the lock, the analog input pin is held up at the maximum analog reference voltage (3.3V). The key logic will use the value from the ADC within the PIC to determine which "world" has been opened by the key.

##Key Logic

###Flow Chart

![Flow Chart](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/f2bcda0214300adfe87380640e46307bd2b713f0/keyflowchart.png)

###Alternative Approaches

![Shift](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/f2bcda0214300adfe87380640e46307bd2b713f0/shiftregister.jpg)

•	Reading from a 74HC165 Parallel-in Serial-out Shift Register
If a digital system of encoding the grooves of the key was used, such as the alternative approach stated in the Key Datasheet, this shift register would work. However, since the keys output an analog voltage, a shift register cannot be placed between the voltages to be read and the PIC’s A/D converter. Although this shift register would make it possible to save 1 I/O pin on the PIC microcontroller by using serial communication, it is not a viable option with my preferred choice of key identification.


•	Additional functionality that damages the player holding the lantern 
By testing if incompatible keys are inserted into the lock, additional functionality could be added so that the player holding the lantern receives damage. However, this would require an option within the MAGE system such that the player who is firing can receive their own attack. This alternative approach is not viable because it is not clear whether or not this functionality exists within the MAGE system.

###Key Logic IO

![IO](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/f2bcda0214300adfe87380640e46307bd2b713f0/KeylogicIO.PNG)

##Visual Driver

###Flow Chart

![Visual Driver](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/d6c385f7c537a95078f860360ef5a7159981331e/VisualDriver1.png)

•	This visual driver will use serial communication to write to a shift register that controls the LCD display and an RGB LED driver that uses pulse width modulation to control the color and status of 4 sets of RGB LEDs.

###Alternative Approaches

•	Using parallel communication to write to the LCD Display

This option is a viable alternative for our project but it is not my preferred choice. By using parallel communication, more of our I/O pins are used. By using serial communication, less I/O pins can be used to control the same number of outputs. Since there are many pins we need to use for different aspects of the project, it makes sense to try and use as few as possible.

•	Writing to programmable RGB strips instead of using an LED driver

This option is a viable alternative for our project, but it would possibly require an external power source. Programmable RGB LED strips draw around 2-3.5 Amps per meter. Putting them within the lantern would require facing them towards each of the 6 sides since the strips have a non-transparent back on them that makes the light directional. By using frosted RGB LEDs instead with a LED driver, we can have a better spread of light that our lantern emits.

###Visual Driver IO

![IO](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/d6c385f7c537a95078f860360ef5a7159981331e/VisualDriver2.PNG)

##LCD 

###Primary Choice

HD44780 LCD Display

![lcd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/95d08a53a31aa8d84e4f057f00f98a10ac4ea333/LCD1.jpg)

###Alternative Approaches

•	Nokia 5110 graphical display with PCD8544 controller
This alternative is possible to use with a PIC microcontroller. However, since it is a graphical display instead of a character display, the communication is somewhat more complicated to achieve the same tasks. Additionally, this display requires more I/O pins of the PIC than using a HC44780 display with shift registers.

•	CD4094 Serial-in Parallel-out Shift Register

The CD4094 is a viable alternative to the SN74HC595, however the Texas Instruments chip has better documentation regarding how the chip works.

###LCD IO

![io](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/95d08a53a31aa8d84e4f057f00f98a10ac4ea333/LCD2.PNG)

###Block Diagram

![bd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/95d08a53a31aa8d84e4f057f00f98a10ac4ea333/LCD3.png)

##Visual Explaination

The LCD that I chose for the lantern is the HD44780 character display. This display is capable of displaying the amount text we need. It is small enough that it won't take up a large amount of space within the lantern, yet large enough to be clearly readable. While this display is powered by 5V, it is capable of reading the 3.3V logic signals from the PIC.
By pairing this display with the SN74HC595 shift registers, it is possible to save I/O pins on our PIC to use for other aspects of the project. Our PIC will use 2 digital pins to write to the shift register and 1 digital pin for the "enable" input of the LCD display. The visual logic for the LCD will set the correct parallel outputs on the shift register before toggling the enable pin to send the appropriate text or command. The visual logic will allow the PIC to clear the display, set the cursor location, and write characters.

***NOTE: Research Datasheet primary option is different than what I actually chose. For this section, I chose one of my alternative approaches***

##RGB LED Array

###Primary Choice

TLC59711

![rgb](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/e3a80e4099fefffc200c82d8df9febce1c392fc6/LED1.jpg)

###Alternative Choices

•	TLC5947
This is the most viable alternative compared to my preferred choice. This driver allows a microcontroller to control up to 8 RGB LEDs individually using PWM, as opposed to the 4 that the TLC59711 can control. However, these extra LEDs won’t be needed for the lantern since some of the LEDs will be powered in series anyway.

•	SN74HC595 Shift Register, Switching MOSFETs, and common cathode RGB LEDs
This alternative would work with a PIC microcontroller, but compared to my preferred choice, it is not a viable option. Because the color of the LEDs is controlled using PWM, this design would limit the possible color options. It would also require more power overall since the LEDs would only be either fully “on” or fully “off.”

•	Adafruit NeoPixel Digital RGB LED Strips
This approach could possibly work with a PIC microcontroller, but it was initially designed to work with Arduino. While it would be possible to build a library for this device, the power requirements keep it from being a viable option for use with our lantern. These strips draw between 2-3.5 amps per meter at maximum, depending on the spacing of the LEDs on the strip.

•	FLR-100WAS-RGB 10mm RGB LED

This LED is a viable option for the project. However, it has a high forward voltage than 5mm LEDs and is not as bright, according to its datasheet. Additionally, it is more expensive than 5mm LEDs. Therefore, the 5mm LED listed in this datasheet is my preferred choice.

•	YSL-R596AR3G4B5C-C10 5mm RGB LED

This LED is comparable to my preferred choice. However, according to its datasheet, it is not as bright as the 5mm RGB LED that I have selected.

###RGB IO

![io](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/e3a80e4099fefffc200c82d8df9febce1c392fc6/LED2.PNG)

####Pinout

![pinout](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/e3a80e4099fefffc200c82d8df9febce1c392fc6/LED3.png)

####Electrical Characteristics

![ec](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/e3a80e4099fefffc200c82d8df9febce1c392fc6/LED4.png)

##RGB LED Array Explaination

The RGB LEDs mounted within our lantern will alert other players which attack we are currently using. The common RGB LEDs I chose are frosted to allow the colors to be mixed more clearly. For the LED controller, I chose to use the TLC5947 LED Driver. This driver allows 24 channels to be controlled individually with 12-bit PWM. This means that it can control up to 8 RGB LEDs individually. However, if necessary, more LEDs can be added in series later on, as the channels are constant current sinks.
The visual driver that controls this board will be able to both set the colors of each LED and control whether they are on or off individually. This allows for the creation of basic animation for attacks.


******Change TLC59711 to:*****
Although the TLC59711 LED Driver is very similar to my primary choice, the TLC5947, the 59711's extra PWM resolution is not necessary for our project. It is preferred for our lantern to be able to control a greater number of LEDs with a lower resolution than to control a smaller number of LEDs at a greater resolution.