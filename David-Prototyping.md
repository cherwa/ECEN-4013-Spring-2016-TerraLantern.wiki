#David Prototyping
##Power

![BD](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/jk.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/jk.png)

To power our project, we have a 6600mAh battery that will connect to two voltage regulators. One regulator will output 5V and the other will output 3.3V. The regulators will then feed into a MOSFET that will come off a low voltage cut-off circuit that will compare a reference voltage and the battery voltage. When the battery voltage goes below the reference voltage, it will turn off power to the circuit. I will detail every stage of my circuit below. 

###Battery

The battery chosen for this project was a 6600mAh, 3.7V battery. When fully charged this battery is 4.2V. To prototype this battery I used a LIPO Balance Charger. With this device I was able to set a constant current draw from the battery. I chose 1A current draw and left the battery hooked to the device for two hours to simulate our two hour time restriction. Our battery was not fully charged, so it started at 3.7V, quickly dropped and became steady at 3.3V. It never went under 3.2V in the two hours. This means that our battery should be way more than enough to power out project due to the fact that we will not be pulling 1A for two hours constantly. 

![Battery](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Battery.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Battery.png)

![Table](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Battery1.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Battery1.png)

![charg](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Battery2.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Battery2.jpg)

###Charger

To charge this project a simple, USB battery charger was purchased. By soldering a 1k ohm resistor onto the board, the circuit is programmed to charge the battery at 1000mA. There are lights surface mounted onto the board that indicates charging, power, and when it is done charging. There is an USB input, a Battery JST connector, and a Load JST connector. The load connector will be used to connect the project to. 

![charging](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Charging1.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Charging1.jpg)

![d](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Charging.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/Charging.jpg)

###Voltage Regulator

For our circuit, we will require two voltage regulators. One will supply 5V and the other will supply 3.3V. The regulators have a large range for input voltages, but our inputs will always be between 4.2V and 3.0V. At all voltages within the input range, it will will always output 5V and 3.3V respectively. 

For prototyping I hooked each regulator up to a load that drew 1A from the regulators. With a 1A current draw I was able to read .5A at 3.3V and .6A at 5V. 1A is way overkill, but knowing the regulators can handle that much current boads well for this project. 

![reg](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/l.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/l.png)

![c](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/gh.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/gh.png)

![milled](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/rt.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/rt.jpg)

####3.3V

![3.3](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/3.3Volts.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/3.3Volts.png)

![3.3f](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/3.3Volts1.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/3.3Volts1.png)

![3.3d](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/3.3Volts2.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/3.3Volts2.jpg)

####5V

![5](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/fivevolt.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/fivevolt.png)

![tab](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/fivevolt1.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/fivevolt1.png)

![d](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/fivevolt2.png.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/2833a346bb7b9d3c56e66dedd1bf71afed1a7e2a/fivevolt2.png.jpg)

###Low Voltage Cut-off

![circuit](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/50.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/50.png)

![ulti](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/57.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/57.png)

![3d](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/kk.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/kk.png)

![milled](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/jg.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/jg.jpg)

The low voltage cut-off circuit takes in a reference voltage of 3.3V from the 3.3V regulator. It is passed through a voltage divider consisting of a variable resistor (50K ohm) and a 300k ohm* resistor which makes the voltage 3.0V. This is then passed into the non-inverting pin of the comparator. The battery is input into the inverting pin. The comparator will compare the two voltages. When the battery is larger than 3.0V, the comparator will output 0V, and when the battery goes below 3.0V, the comparator will output 3.3V. The output of the comparator will then become and input onto the gates of two p-channel MOSFETS. One Source pin of a MOSFET is hooked up to the ouput of the 5V regulator while the other is connected to the output of the 3.3V regulator. This means that when the gate is low, it will output 5V and 3.3V respectively. This means that when the battery drops below 3.0V, the comparator will output a high voltage and the ouput of both MOSFETs will output 0V, and when the battery is above 3.0V, the comparator will output 0V, and the MOSFETs will output 5V and 3.3V respectively. The ouputs of the MOSFETs will then be fed to the power rails that will ultimately power our project. 

*The variable resistor was set at 10kohm and the value of the 300k ohm resistor used in prototying was 270k ohm. 

![out](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/hhh.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/hhh.png)

![out](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/lll.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/lll.png)

![table](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/fgfg.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/fgfg.png)

There is a 300k ohm resistor connected in a feedback loop. This become an hysteresis loop. This means that as the battery discharges, it will cut off at 3.0V, but when you are charging the battery, the circuit will not turn back on until 3.1 or 3.2 Volts. This will ensure a cut-off has been achieved, and will ensure the battery will not return power prematurely which could damage the battery. 

![discharge](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/nnnn.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/nnnn.png)

![discharge](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/ppppp.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/ppppp.png)

![tables](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/gggggggg.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/gggggggg.png)

![testing](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/m.jpg)


