![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.Title.JPG)

 

##Microcontroller Selection  

General:
				MICROCONTROLLER BASELINE REQUIREMENTS

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.Table1.JPG)  
**Note: In addition, it’s desired to have a minimal number of pins with a PDIP package for decreased final product board space and breadboard application prior to prototyping.  
  
When looking for a PIC microcontroller, a PIC that meets these requirements and is in the PIC18 family is desired. Team 4 Arcane Testudo has some familiarity with the PIC18 family. The following picture represents minimum connections and is applicable to every MCU within the PIC18F family.  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/Minimum.Connections.png)  
  
**Option A: PIC18F26K22-E/P PDIP package**  
•	Cost: $2.85
•	Internal clock 16MHz up to 64MHz
•	Two external clock modes up to 64MHz
•	Operating voltage 2.3 – 5.5V
•	High-current Sink/Source 25mA/25mA

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.Pic.png)

**Option B: PIC18F46K2-E/P  PDIP package**  
•	Cost: $3.48
•	Internal clock 16MHz up to 64MHz
•	Two external clock modes up to 64MHz
•	Operating voltage 2.3-5.5V
•	High-current Sink/Source 25mA/25mA
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.PicB.png)

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.Table2.png)
  
**Note: EUSART is compatible with UART USART can be configured to be Asynchronous by writing to the TXEN, SYNC, and SPEN configuration registers.   
  
Option A and B are very similar; they both meet the baseline requirements with the exception that PIC18F46K22 has 11 more I/O pins, and 1 additional ECCP module meaning more PWM outputs. 
   
They were chosen within the same family due to an easy transition should Option A fail to meet team adaptations as the design process progresses. This decision is justified by team Arcane Testudo desiring a minimal number of pins while still maintaining functionality in order to reduce PCB space. On the following page, each Team Module is allocated to the proper pin position for both MCU options.



**Option A Pin Allocation:**
Option A is able to capture every peripheral needed and keep total pin number to a minimum. 

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.Table3.png)


**Option B Pin Allocation:**  
Option B also meets baseline requirements with the exception of minimizing pins. Option A was chosen solely for this reason as it would reduce cost for PCB board design. Option B is a simple transition and offers pin space for an I2C bus, external clocks, and two additional hardware interrupts.  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/J.Table4.png)
  
**Sources:**  
http://ww1.microchip.com/downloads/en/DeviceDoc/41412F.pdf  
https://electrosome.com/adc-pic-microcontroller-hi-tech-c/    
http://www.instructables.com/id/How-to-choose-a-MicroController/   