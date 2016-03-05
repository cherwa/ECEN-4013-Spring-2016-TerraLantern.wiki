#Brandon Twilley's Research

##Arrangment in System 
![AiS](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/118fa0044000a569e8dc5d84dbd643b44662cd92/5.png)

##Amplifier

The operational amplifier chosen was the OPA 134.  

![Amplifier Circuit](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/3628807ba0956ce5a6ddaccc7bcf3ca4e0833ef4/d.png)

For our circuit, I chose a 3k Ohm resistor running between our negative pin and our ground, while our potentiometer runs up to 5k ohm.  This gives a gain range up to 3.5 for our circuit.  Our circuit is expected to take in approximately 1.2 volts and output a maximum of 2.67 Volts to power our speakers.  

####OPA 134

![OPA](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/118fa0044000a569e8dc5d84dbd643b44662cd92/er.png)

This was the preferred op amp for this experiment. This op amp was chosen for the high sound quality, simple interface, and an appropriate voltage range for our project.  

####AD8610

![AD](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/118fa0044000a569e8dc5d84dbd643b44662cd92/6.png)

The AD8610 has a low-noise, low-bias current that makes it a wonderful choice for our project.  Unfortunately, the main problem with the AD 8610 was that it did not fit our preferred voltage range.  Otherwise, this op-amp would be a wonderful selection for our op-amp. 

##Microcontroller to Sound Module

![somo](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/56953d3a6ed740563713e9bd4a7595604882234c/fgg.jpg)

The system chosen for the sound module was the SoMo-II.  The SoMo-II was chosen for the higher sound quality, and easier interface between the module and the microcontroller.
The memory load expected for the SoMo-II SD card are well within its limitations.  There is expected to be, at most, 12 minutes of MP3 sound data stored between 8 files.  This translates to, at most, 12 Megabytes of data.

####Initialize SoMo-II

![a](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/56953d3a6ed740563713e9bd4a7595604882234c/fgh.png)

####Microcontroller-SoMo-II interface blocks

![flowchart](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/56953d3a6ed740563713e9bd4a7595604882234c/fgj.png)

####Connection Diagram

![](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/e1b37fde698c606da4216f864d5100be57cd01df/fgk.png)

##Speaker

![speaker](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/0a4fac01f38f9639289b5e0bcdae2ef37b4d70a1/speaker.jpg)

The system chosen for the speaker was the DROK full range speaker.  The DROK speaker was chosen because it fit our packaging dimensions very well, had wonderful documentation, was cheap, light, and had high decibel sensitivity.  Overall, the smallest and best documented speaker was the DROK mini speaker.  That’s why I chose this speaker
Finding datasheets for speakers were impossible to near-impossible, however some of the important qualities needed for research could be found on Amazon, so I used that site as a source for speaker properties.   

![waves](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/0a4fac01f38f9639289b5e0bcdae2ef37b4d70a1/sr.jpg)

###Alternatives

Philmore Square speaker

![s2](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/57847f20d84d847a9cfb9a5478be077b50bb3511/s2.jpg)

The Philmore speaker may have been sufficient for this project, however it’s large enough to not give much flexibility to fit inside our proposed lantern.  Also, important information such as the dimensions and decibel sensitivity weren’t found.  Otherwise, this would have been a viable part.

##PCB Packaging
###Program used: 

The program used to design the PCB Packaging will be done in Ultiboard.  I chose Ultiboard over altera due to familiarity and comfort with the user interface of the program.  I know, as well how to convert files from Multisim to Ultiboard.  The files that will be imported into Ultiboard will be done through gerber files.These gerber files will be edited in Ultiboard.

###Packaging layout:  

* The PCB layout will be divided into 2 modules, with the Key and LCD module located at the top of the lantern.  The lamp’s Bottom PCB module will be custom made and hold most of the PCB modules.I have around 4 inches of diameter with which to work in the lantern.  The biggest concern will be fitting the Speaker and the battery system within the drum.  The exact dimensions of the upper PCB module are not known, but are expected to be less than 4 inch diameter.   

###Constraints: 

###Bottom Container constraints: 

•	Fits within a 4 inch diameter in bottom drum.

•	Must fit battery.

•	Must fit Speaker and audio system.

•	Must have out-port for multi-color LED braid

•	Must tie to top module

•	Must have 4 LED positions built into packaging.

•       Allows for recharge port in battery.

My main concern is allowing the speaker and battery to fit into the lantern with the entire PCB package.  Infrared LED’s, microcontroller, and Audio will be tied into the same PCB package.  I am still not sure how the battery will be tied into the PCB packaging.  I will try to integrate it with the main Bottom PCB packaging, however that may be difficult.

###Top Packaging constraints: 

•	Fits a small LCD screen for interface

•	Fits Key modules


Both of these modules must connect to each-other.  This will be a major problem with LCD communication as it needs a much longer SPI interface than given.  It may be possible to hide these wires, but I doubt it.  
