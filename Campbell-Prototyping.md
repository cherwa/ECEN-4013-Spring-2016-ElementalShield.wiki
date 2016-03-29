
Block Diagram









                         





 
		LEDs

Section 1:		Block Details, prototype function: 
     
                         					Sources: [1],[2]                           	
 

Section 2: 	Software/hardware inputs

Input Name	Description of Signal	Expected Range
Data	5 V logic, high or low; produces “soft SPI”	0 or 5V
Clock	5 V logic, high or low	0 or 5V
VDD	5 V Supply Voltage	5 V, 0-1.8 Amps
Ground	Ground	0 V

Section 3: 	outputs

Output Color	Current(A)
Black	0.031
White	0.748
Green	0.407
Red	0.493
Yellow	0.644
Blue	0.393
Pink	0.625
Orange	0.577
Light Blue	0.599
Rainbow	0.365
TwoColor(G,Y)	0.634
TwoColor(LtBlue, White)	0.744
TwoColor(R,Purple)	0.494
TwoColor(Orange, Yellow)	0.648
TwoColor(R,G)	0.505
TwoColor(White, Yellow)	0.681
Moving Rainbow	0.402

Section 4:	Signals at Test Points

T.P. Name	Description of Signal and measurement conditions	Range of Values
Amperage	Current drawn by LEDs	0.03-0.748 A
Data	Data Signal- 5 V logic	0 or 5 V
Clk	Clock Signal- 5 V logic	0 or 5 V



Logic
Section 1:		Block Details, prototype function: 
























Section 2: 	Software/hardware inputs

Function Name	Description	Input Parameters	Return Value
addHit	Displays an LED response and updates the timer and hit list	# of hit, type of hit	n/a
damage	Will reflect damage done to player from 4-hit	Type of hit	n/a
updateCounter	Updates counter display	Counter value	n/a
removeHit	After a reflection, displays the reflection and reduces the stack	#of hits, type of reflection	n/a
stopLED	Turns of LEDs (LEDs are continually PWM driven)	n/a	n/a
death	Displays the “death” screen 	n/a	n/a
reset	Zeroes out the stack of hits	n/a	n/a

Section 3: 	outputs

Function Name	Description of expected outputs to function	Input Parameters	Return Value
damage	Displays the damage or death screen on the LCD and turns the LEDs red	Damage type	N/A
addHit	Adds the hit to the LCD and resets the timer; Turns the LEDs the appropriate color	#hit, type	N/A
removeHit	Changes the hit to “Reflected!” on the LCD; Turns the LEDs the appropriate color	#hit, type	N/A
updateClk	Updates the LCD clock display	Counter value	N/A
changeAll	Changes the color of every LED	Color	N/A
twoColorBigDot	Two-color moving LED display	Color1, color2	N/A
twoColorBigDotBack	Backwards moving two-color LED display	Color1, color2	N/A
Rainbow	Rainbow array LED display	Starting Color	N/A

Light Reactions

Damage: 
•	Damage: Red
•	Fire: Red/Orange
•	Water: Blue
•	Thunder: Yellow
•	Poison: Green
•	Ghost: White/Purple
•	Psychic: Purple/Pink
•	Super Attack: Red/Yellow
Stun:
•	Stun: Yellow
•	Ice: Light Blue
•	Rock: Orange/Black
•	Shadow: Blue/Black
Healing:
•	Heal: Blue/White
•	Wind : Yellow/White
•	Light: Rainbow




4 Digit 7-Segment
Section 1:		Block Details, prototype function: 

       






       


Sources: [1], [3]
 
Section 2: 	Software/hardware inputs

Input Name	Description of Signal	Expected Range
Vin	5 V	5 V
Gnd	Ground	0 V
SCK	SPI clock- 5 V logic- Low or High	0 or 5 V
SSR	SPI Chip Select (Red)- 5 V logic- Low or High	0 or 5 V
SSG	SPI Chip Select (Green)- 5 V logic- Low or High	0 or 5 V
SDI	SPI Data in- 5 V logic- Low or High	0 or 5 V


Section 3: 	outputs

Output  Name	Description of Signal	Expected Range
Display	7-Segment Display	N/A

Section 4:	Signals at Test Points

T.P. Name	Description of Signal and measurement conditions	Range of Values
Amperage	Current drawn by 7-Segments (with LEDs)	0.419-1.045 A









Sources:
[1]: http://ww1.microchip.com/downloads/en/DeviceDoc/41412F.pdf
[2]: https://www.adafruit.com/datasheets/APA102.pdf
[3]: https://www.sparkfun.com/products/11644
