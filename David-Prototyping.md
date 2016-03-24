#David Prototyping
##Power

To power our project, we have a 6600mAh battery that will connect to two voltage regulators. One regulator will output 5V and the other will output 3.3V. The regulators will then feed into a MOSFET that will come off a low voltage cut-off circuit that will compare a reference voltage and the battery voltage. When the battery voltage goes below the reference voltage, it will turn off power to the circuit. I will detail every stage of my circuit below. 

###Battery



###Charger

###Voltage Regulator

![reg](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/l.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/l.png)

![c](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/gh.png)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/gh.png)

![milled](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/rt.jpg)

[Source](https://raw.githubusercontent.com/cherwa/ECEN-4013-Spring-2016-TerraLantern/80fa66b1ff1b91f77b9c5f5a61ecff859aca5d69/rt.jpg)

####3.3V


####5V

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


