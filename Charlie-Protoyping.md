#Charlie Prototyping

##MCU

###Block Diagram

![bd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie1.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie1.png)

###Flow Chart

![fc](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie2.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie2.png)

###Inputs

![inputs1](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie3.png)

![dddd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie4.png)

![inputs3](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie5.png)

Example test procedure

1)	Power on device, by supplying 3.3v to the red/black wires. Observe boot sequence of all 3 LEDs lighting up for 1.5 seconds. Connect Bluetooth terminal to device, observe “BOOT SUCCESS”

2)	Test the key reader input interrupt by supplying vcc/gnd to the gray pin (RB1)
 
3)	Test TRISCTRL by sending the command “TRISCTRL RB1 0 kD$”, and attempting to use the gray pin to test the input interrupt. Reverse this process by sending 1 as value and test again.

4)	Test LATCTRL by sending the command “LATCTRL RA1 1 kD$” and viewing the newly lit LED. The LEDs are on RA0, RA1, and RB0. RB is white, RA0&1 are blue. Reverse this if desired. 

5)	Test dummy command by sending whatever you want, waiting for a few seconds, then seeing that it discards the command. Test any dummy command you want. 

6)	Test “portals” by issuing the command “KEYSIM WATER kD$”. All 7 portals are available. (water, ice, fire ,lightning, plasma, earth, sky) End the portal life prematurely by using keyname = “NONE”. case sensitive. 

     a.	Observe the following: 
          [1] IR packets are simulated by sending UART strings, and that these IR packets are send in regular intervals. Check that they are properly timed.

          [2] Bluetooth heartbeat still regular and properly timed while sending IR 

          [3] sound file “played” by sending a UART string to Bluetooth terminal, indicated by LED#2, (BLUE)
          (this is similar, but more resource intensive than passing a string to the SOMO)

          [4] light show “played” by sending uart string to Bluetooth terminal, indicated by LED#3, (WHITE)

          [5]All timing is handled by timer interrupts, and is thus, all actions maintain regular intervals.

          [6] the portal automatically shuts down after max. 60 seconds. (15 seconds for earth portal, 60 for fire,  etc.)

![blute](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie6.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie6.png)

![bssss](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie7.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie7.png)

###Outputs

![out](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie8.png)

![dd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/b16c0644bdd51c59ad6e416e7ef00544fe291612/charlie9.png)
 
