Team member: Raymond Anderson
•	Logic responsibilities:  Voice dB detection, IR transmit, IR receive
•	Hardware responsibilities:  Voice dB circuit, IR transmit and receive circuits

 
 
























My pins
Name	AKA	Pin #	Need	Approximate current
RB0	CCP4	21	PWM out	100 mA
RB3	 	24	IR receive	3-5 mA
RB$	AN11	25	Analog Voice	500 uA

IR PROTOCOL
The MAGE 2 protocol uses a 38 kHz carrier frequency for sending the IR data. The duty cycle is 25%. Receive 180 degrees. Transmit 35 feet and 90 degrees. 
Specifications:						
• Wavelength:		940-950nm				
• Optical Power:		≥ 1mW/m²				
• Carrier Frequency:		38KHz  25% Duty				
• Recommended Receiver:		TSOP75438 or TSOP75238					
						
• Packet Structure:	(highlight fields for more information)			
DESCRIPTION	START	ID	SPELL	STR	UNI	CRC	
Hex	X	45	0	0	0	12	CC	
Binary	X	01000101	00000000	00000000	00000000	00010010	11001100	
Enter values in the blue fields to see an example bitstream and CRC			
								
								
• Bit Encoding:								
 
 
 





































































































 
 
 
