#David Jennings Research

##Battery 

###1st Choice

![6600mAh Battery](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/3f2c831a043f38d5bc639a718b48b8e4cafc86d2/353-03.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/3f2c831a043f38d5bc639a718b48b8e4cafc86d2/353-03.jpg)

Made with 3, load balanced, 2200 mAh lithium ion batteries. Each battery can provide 4400 mA which can provide a max current of 13 A. The lantern won’t need to draw more than 1.2A at a time. It has a PCM circuit on it which provides protection to the cells. This is much needed to ensure the safety of our project. It comes with a standard JST connector that will be able to work with either option for the charger circuit. 

[Battery](https://www.adafruit.com/products/353)

[Battery Datasheet](https://www.adafruit.com/images/product-files/353/C450_-_ICR18650_6600mAh_3.7V_20140729.pdf)

![Dimensions](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/f9bcc01edb8127da2b35b2d91e13684a470d7a65/Research/Battery/Battery%20Dimensions.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/f9bcc01edb8127da2b35b2d91e13684a470d7a65/Research/Battery/Battery%20Dimensions.png)

###2nd Option

![Battery 2](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/d2c647c87d0ae5fbc8ad957b5048144266fa8e59/Research/Battery/2nd%20option.jpg) 

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/d2c647c87d0ae5fbc8ad957b5048144266fa8e59/Research/Battery/2nd%20option.jpg)

This 6Ah battery consists of 3 2000mAh LiPo batteries. This battery is my second choice but could just as easily be used as a first option.This battery has a slightly better charge rate. I am choosing to use my first option because it has a higher capacity

[Battery](https://www.sparkfun.com/products/8484)

[Battery Datasheet](https://cdn.sparkfun.com/datasheets/Prototyping/6000mAh-3.7V-P-1S3804AD.pdf)

##USB Charger

###1st Option
![1st Option](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/0cbef05d70000bf8106f1a996d77ff0465004010/Research/Charger/1st.jpg) 

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/0cbef05d70000bf8106f1a996d77ff0465004010/Research/Charger/1st.jpg)

USB LiIon/LiPoly charger - v1.2
This is a Lithium Ion and Lithium Polymer battery charger based on the MCP73833. It uses a USB mini-B for connection to any computer or 'USB wall adapter'. Charging is performed in three stages: first a preconditioning charge, then a constant-current fast charge and finally a constant-voltage trickle charge to keep the battery topped-up. The fast-charge current is 500mA by default, but is easily adjustable from 100mA up to 1000mA by soldering a through-hole resistor on-board.

This board is great for DIY projects because it has 3 indicator LEDs - one for power, one for charging status and a third that indicates when charging is complete. Keep the battery connected to the charger and pass power through the additional JST connector using the included cable!


[USB Charger](https://www.adafruit.com/products/259)

[Charger Datasheet](https://www.adafruit.com/datasheets/MCP73833.pdf)

###2nd Option

![2nd Option](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/0cbef05d70000bf8106f1a996d77ff0465004010/Research/Charger/2nd.jpg) 

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/0cbef05d70000bf8106f1a996d77ff0465004010/Research/Charger/2nd.jpg)

USB LiPoly Charger
Description: If you need to charge LiPo batteries, this simple charger will do just that, and do it fast! The SparkFun USB LiPo Charger is a basic charging circuit that allows you to charge 3.7V LiPo cells at a rate of 500mA or 100mA. It is designed to charge single-cell Li-Ion or Li-Polymer batteries.
The board incorporates a charging circuit, status LED, selectable solder jumper for 500mA or 100mA charging current, external LED footprint, USB input, two pre-installed JST connectors for SYS OUT and BATT IN, and (back by popular demand) a barrel jack connector.
There is also a ‘SYS OUT’ with a pre-installed JST connector which allows you to connect the charging circuit directly to your project so you don’t need to disconnect the charger each time you want to use it.


[USB Charger](https://www.sparkfun.com/products/12711)

[Charger Datasheet](http://cdn.sparkfun.com/datasheets/Components/General%20IC/33244_SPCN.pdf)

##Voltage Regulator

For voltage regulators, our project will need two. One will regulate 3.3V and one will regulate 5V. For both Buck and Boost operations I have chosen to use a TPS6300x chip. The ‘x’ varies between 1 and 2 depending on the 5 or 3.3 volts being regulated. This chip is adjustable while also have a fixed output voltage in each chip depending on the ‘x’. To configure the fixed output you just connect the feedback pin with the Output pin. Both the 3.3V and 5V regulator will output a fixed current of 1.6A which will be more than enough to power the individual parts of the Lantern. If larger volatages are needed for the project, the chips can be programmed to output variable volages. For our circuit though, the fixed voltages should be enough.

![Regulator Circuit](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/master/Capturereg.PNG)

[Regulator](http://www.digikey.com/product-detail/en/TPS63001DRCR/296-19643-1-ND/1016512)

[Regulator Datasheet](http://www.ti.com/lit/ds/symlink/tps63001.pdf)

##Low-Voltage Cut-off Circuit

![Cutoff Circuit](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/763a04c3e28ac1187a9b14b95bffe4e681fe6b35/lv.PNG)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/763a04c3e28ac1187a9b14b95bffe4e681fe6b35/lv.PNG)

The battery come preinstalled with a PCM circuit, which provides general circuit protection. The PCM board will shut the power off at 3 Volts. I would like to implement a 3.3V cut-off circuit into the project. The reason for doing this is to provide better protection for my battery, and the project overall. To do so, I have taken a past design from a group last semester and made it work for my system. Taking advice from Ben Browning, I created a cut off circuit for my project. The circuit will use a comparator chip to compare a reference 3.3 voltage from the regulator and comparing it to the discharging battery. The output of the comparator chip will then be sent to a MOSFET once the turn off signal is sent to the MOSFET, it will switch off power to the battery. This means that once the battery level is below the 3.3 reference voltage, it will turn off power to the circuit. The alterations I have made to suit my project involve the fact that I also have a 5 volt regulator in my project. Instead of just having 3.3 volts regulated, I am also having 5 volt. To make sure that the battery shuts both the 3.3 and 5 volt regulators off once it reaches 3.3 volts, I have added an extra p-channel mosfet into my design. This will switch off the power to the enable pin in the regulator, ensuring that both 3.3 and 5 volt regulators are turned off and power is completely shut off from the circuit. 

###Comparator 1st Option

My first option for the comparator is the TC75S70L6X. It is a small chip which coincides with my desire to keep hardware small to fully maximize the space on the project board. The price is a nice $0.62. This will allow me to order multiple chips because I am anticipating burning through a couple. The current draw for this chip is a minimal 18ua, which makes is a very attractive solution.  The only downfall is the chip is incredibly small. If I cannot mill or solder it, I will have to consider another option. 

[Comparator](http://www.digikey.com/product-detail/en/TC75S70L6X,LF/TC75S70L6XLFCT-ND/4824177)

###Comparator 2nd Option

My second option for my comparator chip is the TS9001-1IJ5T. 

[Comparator](http://www.digikey.com/product-detail/en/TS9001-1IJ5T/TS9001-1IJ5TCT-ND/3622663)

[Comparator Datasheet](http://www.silabs.com/Support%20Documents/TechnicalDocs/TS9001.pdf)

###MOSFET

My first choice for the P-Channel MOSFET is the BSH205G2.

[MOSFET](http://www.digikey.com/product-detail/en/BSH205G2R/568-12533-1-ND/5395549)

[Datasheet](http://www.nxp.com/documents/data_sheet/BSH205G2.pdf)


#USE THIS COMPARATOR
[Comparator Link](http://www.digikey.com/product-detail/en/microchip-technology/MCP6541RT-E%2FOT/MCP6541RT-E%2FOTCT-ND/1969571)

#Potentiometer 

[Source](http://www.digikey.com/product-detail/en/bourns-inc/3362P-1-503LF/3362P-503LF-ND/1003342)
[Source 2](http://www.mouser.com/ProductDetail/Bourns/3386P-1-103LF/?qs=sGAEpiMZZMtjJbtednZihvVJ%252bHqmIeJb)

#[How to Use Git](https://github.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/wiki/How-to-use-Git)