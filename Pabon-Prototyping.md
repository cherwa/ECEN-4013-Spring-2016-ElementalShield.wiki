










 









Shield Battery Charger
 

Requirements:
•	Charge 3 cell LI-Ion battery pack.

Prototype:
•	Tenergy TLP-4000 Universal 1A Smart Charger for Li-Ion/Polymer Battery Pack (3.7V-14.8V 1-4 Cell)






Shield Battery

        

Requirements:
•	Power all electronics on the shield for maximum of 2 hours.
•	Electronics will draw ~1400mA at ~5v and ~800mA at 3.3v.
•	Power 1 meter of LED’s for a maximum of 2 hours -LED’s will draw ~2000mA at ~5v.
Prototype:
•	TrustFire 5000maH (3 cell) 11.1 volt Lithium Ion battery.



Test Procedure:
•	To make sure we are sourcing enough current from the battery to meet our required 4 amps, the following test procedure was conducted.
•	The Battery was discharged using the imax B6 charger at 1A discharge rate, and allowed to discharge for 2 hours.
•	The voltage level on the battery was measured every 15 minutes and the following data was collected.
•	From the results of the experiment we can conclude that the battery capacity will be more than sufficient for powering the electronics and LED’s on the shield.

 

Time (minutes)	0	15	30	45	60	75	90	105	120
Voltage (volts)	12.24	12.07	11.85	11.73	11.59	11.48	11.34	11.18	11.06


Shield Power Regulators
**5 Volts**
Requirements:
•	Must be able to provide 5 volts and up to 3400 mA of current for a maximum of 2 hours.
•	One regulator will be exclusively to power the LED’s.

 

Prototype:
•	The prototype regulators consisted of a 5v switched mode power supply (SMPS).
 
Test Procedure:
•	To test the voltage and current characteristics an input voltage was ramped between 6 and 13 volts and meters were attached to the output voltage test points.
INPUT VOLTAGE	OUTPUT VOLTAGE (Regulator 1)	OUTPUT VOLTAGE (Regulator 2)
6.0	5.01	5.02
7.0	5.01	5.02
8.0	5.01	5.02
9.0	5.01	5.02
10.2	5.01	5.02
12.1	5.01	5.02
13.0	5.01	5.02

**3.3 Volts**
Requirements:
•	Must be able to provide 3.3 volts and up to 800 mA of current for a maximum of 2 hours.

 
Prototype:
•	The prototype regulators consisted of a 3.3v buck-regulator.
 
Test Procedure:
•	To test the voltage and current characteristics an input voltage was ramped between 6 and 13 volts and meters were attached to the output voltage test points.

INPUT VOLTAGE	OUTPUT VOLTAGE (Regulator 1)
6.0	3.28
7.0	3.28
8.0	3.28
9.0	3.28
10.2	3.28
12.1	3.28
13.0	3.28
Shield Battery Indicator
Requirements:
•	Be able to visually tell if the shield battery is on/off and what the charge % is.
•	Must be low power consumption.

 





Prototype:
•	4-bit comparator chip to compare discrete predetermined voltage levels against the battery voltage level to approximate how much power is left in the battery.

 


Test Procedure:
•	To make sure the battery monitor was behaving correctly, an input voltage was ramped from 12 volts down to 8 volts to test the cutoff voltage of each LED.
•	The cutoff voltages for each LED were slightly different than calculated. This could be due to error in the value of the resistors.

Experimental Input Voltage (V)	Calculated Input Voltage (V)	LED 1 	LED 2	LED 3	LED 4
12.28	12.2+	ON	ON	ON	ON
9.26	9.40	ON	ON	ON	OFF
8.83	8.90	ON	ON	OFF	OFF
8.51	8.65	ON	OFF	OFF	OFF
8.18	8.2V	OFF	OFF	OFF	OFF













Shield’s Packaging 

          
