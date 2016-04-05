#Brandon Prototyping

##Audio


![bd](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon1.PNG)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon1.PNG)

![flow](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon2.PNG)

The audio driver consists of a UART module and various commands to send to our sound module.  In the pic, the sound module commands have a light-weight wrapper surrounding each of the commands you send through UART.  These commands are the initialize_somo() function, for setting important variables for use, the play() function, which takes in a character that represents a song, the set_volume() function, which takes in an integer, and a pause() function which stops the audio.  If pause is sent again, the song continues where it was initially left off.  This functionality may not be useful.  In the play function, repeat mode is automatically set.  None of these functions return anything.

To test the play function, send the command: 7E 0D 00 00 00 FF F3 EF through the RX port.

To test the specify track number, send the command: 7E 03 00 00 01 FF FC EF through the RX port. 

###Programming Flowchart for Audio Driver

![1](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon3.PNG)
![2](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon4.PNG)

For debugging, I used a Bluetooth terminal to send and receive strings of bytes being sent through UART.  The results below show the commands being sent from the PIC through the Bluetooth module.  Our first picture showcases our play function being sent on a loop.  This will represent all the play commands addressing each of the expected files.

![3](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon5.PNG)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon5.PNG)

Our next result shows the volume command being sent from the PIC through the Bluetooth.  This command is repeated and loops through all 30 variants using a for loop.

![4](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon6.PNG)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon6.PNG)

![5](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon7.PNG) 

![6](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon8.PNG)

![7](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon9.PNG)

![8](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/8f059147ace7e7ace15e087fda54d5ac0b21734d/Brandon10.PNG)
