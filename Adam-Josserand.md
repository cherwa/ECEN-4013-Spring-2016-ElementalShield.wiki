s:
http://ww1.microchip.com/downloads/en/DeviceDoc/41412F.pdf
https://electrosome.com/adc-pic-microcontroller-hi-tech-c/  
http://www.instructables.com/id/How-to-choose-a-MicroController/ 
 

Microcontroller Selection
General:
				MICROCONTROLLER BASELINE REQUIREMENTS
Team Module	Communication	# I/O Pins
IR Recieve	Digital	3
IR Transmit	PWM	1
Voice Control	Analog	1
Motion Control	Analog	3
Toggle Switch	Digital	1
Haptic	PWM	1
BlueTooth	UART	2 (TX/RX)
LCD Visual Feeback	SPI	4 (sck, sdo,sdi,ss)
Audio	Digital	3
LED STRIP	Digital	2
Total #I/O Pins Needed		21
**Note: In addition, it’s desired to have a minimal number of pins with a PDIP package for decreased final product board space and breadboard application prior to prototyping.
When looking for a PIC microcontroller, a PIC that meets these requirements and is in the PIC18 family is desired. Team 4 Arcane Testudo has some familiarity with the PIC18 family. The following picture represents minimum connections and is applicable to every MCU within the PIC18F family.

 













Option A: PIC18F26K22-E/P PDIP package
•	Cost: $2.85
•	Internal clock 16MHz up to 64MHz
•	Two external clock modes up to 64MHz
•	Operating voltage 2.3 – 5.5V
•	High-current Sink/Source 25mA/25mA

 













Option B: PIC18F46K2-E/P  PDIP package
•	Cost: $3.48
•	Internal clock 16MHz up to 64MHz
•	Two external clock modes up to 64MHz
•	Operating voltage 2.3-5.5V
•	High-current Sink/Source 25mA/25mA
 







 
**Note: EUSART is compatible with UART USART can be configured to be Asynchronous by writing to the TXEN, SYNC, and SPEN configuration registers. 
Option A and B are very similar; they both meet the baseline requirements with the exception that PIC18F46K22 has 11 more I/O pins, and 1 additional ECCP module meaning more PWM outputs.
They were chosen within the same family due to an easy transition should Option A fail to meet team adaptations as the design process progresses. This decision is justified by team Arcane Testudo desiring a minimal number of pins while still maintaining functionality in order to reduce PCB space. On the following page, each Team Module is allocated to the proper pin position for both MCU options.















Option A Pin Allocation:
Option A is able to capture every peripheral needed and keep total pin number to a minimum. 




Option B Pin Allocation:
Option B also meets baseline requirements with the exception of minimizing pins. Option A was chosen solely for this reason as it would reduce cost for PCB board design. Option B is a simple transition and offers pin space for an I2C bus, external clocks, and two additional hardware interrupts.
