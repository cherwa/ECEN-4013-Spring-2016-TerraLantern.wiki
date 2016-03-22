#Charles Miller Research

##Bluetooth

![bd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/faea148d57f262b6ad7e00d4dac57c17ee481e3a/bluetooth.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/faea148d57f262b6ad7e00d4dac57c17ee481e3a/bluetooth.png)

![hc](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/faea148d57f262b6ad7e00d4dac57c17ee481e3a/bluetooth2.png)

[Souce](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/faea148d57f262b6ad7e00d4dac57c17ee481e3a/bluetooth2.png)

Bluetooth packets will be received and transmitted by the same transceiver. 
The HC-05 bluetooth transceiver chip is my primary choice. The chip uses AT commands via 2-wire UART channels to communicate to and from the chip. It can be used as master or slave; the clock rate will be determined by our microcontroller. 
The HC-05 is well documented, but not officially, due to its highly varied packaging from many companies, but extensive use in the Arduino community. The pro in this is that it is a simple to use chip, but that the documentation is unspecific and useful on a high level of abstraction at best.
•Simple to use

•Power consumption is low - ~25ma @ 3.3v

•Configurable BAUD 

•AT commands very simple

•Extremely cheap - $4

##Packaging

We want the lantern to be a mythological legend – When the portal opens, we want the lighting effects to look good, our sound to be convincing, and the package to be ultimately aesthetically satisfying. 
Inside the lantern, we’ll have the battery, the speaker, the status display, the main board (consisting of Bluetooth, Audio, MCU and video driver), and the lights. The packaging for each are outlined below: 
Speaker – The speaker will be mounted in what we’re calling the “oil drum”, which is an attachment to the bottom of the lantern, which will be 3D printed to fit the lantern that is purchased. 
Sample image below: 

Battery – The battery will be mounted with the speaker in the “oil drum”

![drum](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b76c973068aca8fe507a2516ac516a529edc4135/drum.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b76c973068aca8fe507a2516ac516a529edc4135/drum.png)

Main board – The main board will be mounted on what we’re calling the “attic”, which separates the dome part of the lantern from the body. The purpose for this is for centralization of cable management. 

Lights – The lights will hang down from the attic, mounted in a spiral around a central column. The attic and column are shown below: 

![d](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/56.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/56.png)

The column will be hollow to allow for RGB LED cable management. 

The status display will be mounted above the keyhole, and will be removable. The mount will be 3D printed as shown below: 

![rac](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/52.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/52.png)

This piece will slide into another piece to allow for removability: 

![s](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/58.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/58.png)

##MCU

![bd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/59.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/243ecd3adb17d37ecd0955d4fc83817594ae95c2/59.png)

Primary approach

I have selected PIC24HJ128GP502
Traits that make it desirable: 

•available in SPDIP packaging for prototyping simplicity 

•21 programmable pins {2 UART channels, 2 SPI channels,1 I2C channel, parallel port, 10 reprogrammable pins, as well as 6x 5V tolerant pins}

•low power mode, watchdog timer to ‘wake up’

•32KHz internal operating frequency & 7.37MHz internal oscillator
 

Frequency


●Visual: SPI uses frequency determined by the clock, and has a maximum determined by circuitry outside the PIC of a few MHz

      ○	Plan A: Ryan uses a separate visual driver to control individual LEDs with PWM

      ○	Plan B: Control individual LEDs with PWM from pic
 
■requires constant update @ 600Hz.

■Plenty of time to do other instructions in between pulses

■Requires heavily interrupted code

      ●	Sound: UART uses standard BAUD rates, of usually no more than 100KHz

      ●	Bluetooth: UART uses standard BAUD rates, of usually no more than 100KHz

      ●	IR: The MAGE protocol depicts that we use 38KHz of envelope frequency on manchester encoding. 
              ○	can operate this simultaneously with other things running if interrupted properly
              ○	38KHz easily reached with 7MHz internal oscillator. 
      ●	Power: Requires nothing from the PIC
      ●	Key Logic: Requires no frequency from the PIC (Analog input)
      ●	Will interrupt idle process and wake up the chip

Memory


Primary PIC selection has 128K flash memory & 8K ram. 128K should be more than an order of magnitude more than what we need, and we should be able to even store animation instruction files on the PIC’s flash, even though the video driver will (plan A) be separate. 
8K of ram is more than enough to buffer PWM instructions and otherwise conserve precious low-power clock cycles. 

Needs

Audio driver is expected to use 1 UART, Bluetooth logic is expected to use 1 UART. Visual drivers are expected to use 1-2 SPI channels SPI is controlled by line clock speed, UART use BAUD. 

Brandon’s initial plan for audio is to use SOMO 2, which employs UART. His alternatives also employ UART. 
The primary plan for the Bluetooth driver [HC-06] will use two UART pins, the secondary plan, [HC-05] also uses two UART pins, and the ternary Bluetooth driver [TI-CC2564] also uses UART. (thus, UART is essential for Bluetooth communications) 
Ryan’s initial plans for visuals are to use a serial to parallel chip, which employs SPI to reduce the number of pins used. His secondary plan employs parallel port, which uses 6-8 pins.
 
The key reader will use analog input pins to read voltage division, this PIC has 10 configurable analog pins, which should be more than sufficient to read from the key reader. 

IR will use 1 pin per 90° cone (4 pins)
