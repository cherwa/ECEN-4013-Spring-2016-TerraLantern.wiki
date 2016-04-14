#Team 2 Integration I

##The Circuit Boards

![Board 1](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_184952.jpg)

This board conatins the circuits for IR, Visual, and Audio.

When working on this board, we ran into several issues. Traces were not connected, some traces were too close to vias causing shorts across the board, etc. After hours of manual fixes, the board finally worked like a charm.

![Board 2](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185022.jpg)

This board contains the circuits for Power, Bluetooth, and our MCU.

This board has several issues as well. The MCU was the wrong footprint as it was too wide for our PIC. The power had a short accross one of the battery inputs, causing a short circuit across both regulators. After cutting traces, and installing a few sockets, both issues were fixed, and worked awesome. 

##The Keys and Locks

![Keys](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185525.jpg)
![](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185546.jpg)

![locks](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185054.jpg)

The keys are a new design by Ryan McIver. Using the same method of a voltage divider to distinguish between four keys, we replaced the 3D printed keys and locks with audio jacks. Inside each jack, a different, distinguisable, resistor is soldered in, and inside each of the two audio "locks" is the same resistor, allowing the ability to use a key no what lock the user uses. 

##The Working System

![together](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185040.jpg)

![power](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185132.jpg)

![](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185136.jpg)

In these photos, the whole system is put together. Packaging is not required for this stage of the process, so this is our final Integration I system. 

##Visual Feedback

![start](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185153.jpg)

Here the Lantern is in IDLE mode, which means that it is ready for a Key. 

![flame](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185700.jpg)

![flame2](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/1cc3085a245683492129fc51553d77641c4c5c06/IMG_20160409_185704.jpg)

Here, the Flame key has been used. There are four indicators on the LCD screen. The first tells you which world you have entered, based on which key you have used. You can see a 22 on the LCD screen, that means the Key has been in lock for 22 seconds. Once the key has been removed, the Latern will go into COOLDOWN mode where it will begin counting down for as long as the key was in the lock. Once the counter has reached 0, another key can be used. There is a health indicator where it says "HP:[114]". The Status indicator shows the status of the game you are playing. The RGB LED Array, changes color based on which key is used. In the final stage of the project, the LEDs will have a different animation for each world.


The next stage of the project is Integration II. We have already designed new boards, and in this next stage we will package everything into a physical Lantern. 





