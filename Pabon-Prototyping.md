
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/3.3v_regulator.jpg)


![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/block.png)  

##Shield Battery Charger
 ![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/charger.jpg)

###Requirements:
•	Charge 3 cell LI-Ion battery pack.

###Prototype:
•	Tenergy TLP-4000 Universal 1A Smart Charger for Li-Ion/Polymer Battery Pack (3.7V-14.8V 1-4 Cell)

##Shield Battery
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/battery1.jpg)
        
###Requirements:
•	Power all electronics on the shield for maximum of 2 hours.
•	Electronics will draw ~1400mA at ~5v and ~800mA at 3.3v.
•	Power 1 meter of LED’s for a maximum of 2 hours -LED’s will draw ~2000mA at ~5v.

###Prototype:
•	TrustFire 5000maH (3 cell) 11.1 volt Lithium Ion battery.

###Test Procedure:
•	To make sure we are sourcing enough current from the battery to meet our required 4 amps, the following test procedure was conducted.
•	The Battery was discharged using the imax B6 charger at 1A discharge rate, and allowed to discharge for 2 hours.
•	The voltage level on the battery was measured every 15 minutes and the following data was collected.
•	From the results of the experiment we can conclude that the battery capacity will be more than sufficient for powering the electronics and LED’s on the shield.

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/Battery_life.PNG)  

##Shield Power Regulators
##**5 Volts**

###Requirements:
•	Must be able to provide 5 volts and up to 3400 mA of current for a maximum of 2 hours.
•	One regulator will be exclusively to power the LED’s.

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/5v_regulator.jpg)  

###Prototype:
•	The prototype regulators consisted of a 5v switched mode power supply (SMPS).

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/5VSchematic.png)
 
###Test Procedure:
•	To test the voltage and current characteristics an input voltage was ramped between 6 and 13 volts and meters were attached to the output voltage test points.

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/5v_test_results.PNG)

##**3.3 Volts**  

###Requirements:
•	Must be able to provide 3.3 volts and up to 800 mA of current for a maximum of 2 hours.

 ![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/3.3v_regulator.jpg)  

###Prototype:
•	The prototype regulators consisted of a 3.3v buck-regulator.
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/3.3v_schematic.png)

###Test Procedure:
•	To test the voltage and current characteristics an input voltage was ramped between 6 and 13 volts and meters were attached to the output voltage test points.

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/3.3v_test_results.PNG)  

##Shield Battery Indicator

###Requirements:
•	Be able to visually tell if the shield battery is on/off and what the charge % is.
•	Must be low power consumption.

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/Voltage_indicator (2).jpg)

###Prototype:
•	4-bit comparator chip to compare discrete predetermined voltage levels against the battery voltage level to approximate how much power is left in the battery.

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/Voltage_indicator_schematic.png) 

###Test Procedure:
•	To make sure the battery monitor was behaving correctly, an input voltage was ramped from 12 volts down to 8 volts to test the cutoff voltage of each LED.
•	The cutoff voltages for each LED were slightly different than calculated. This could be due to error in the value of the resistors.

![](ECEN-4013-Spring-2016-ElementalShield/MiguelProto/blob/master/Prototyping%20Pictures/Voltage_indicator_test_data.PNG)

##Shield’s Packaging 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/Packaging_front.jpg)     
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/MiguelProto/Prototyping%20Pictures/Packaging_rear.jpg)
