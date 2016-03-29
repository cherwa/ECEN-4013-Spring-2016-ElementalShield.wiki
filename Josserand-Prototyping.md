Section 1

	Level 1 Block Diagram






	Toggle Schematic











Section 2 Input signals
Input Name	Description of Signal	Expected Range
PBUTTON(User_Input)	Pushing button creates a short to ground 
Causing low voltage input to Schmitt trigger, the voltage across the PBUTTON will always read 5v due to the parallel cap	V PBUTTON (4.8-5)VDC

5VDC	Main power to circuit, placing ammeter probes across the R4 resistor will give current going through the pushbutton to ground. With PBUTTON open current will be 0 amps, with PBUTTON closed current will be 5mA.	0-5mA
		
		



Section 3 Output Signals
Output 
Name	Description of Signal	Expected Range
Output_Signal (0-5VDC)	Signal leaves the circuit through the inverting Schmitt Trigger Component at 0 volts with PBUTTON open and 5 volts with PBUTTON closed. Signal has a rise time of 9.5ns	0-5vdc
		
		
		

Output Waveform








Section 4	Signals at test points.

T.P. 
Name	Description of Signal and measurement conditions	Range of
Values
		
		
		
		

Debug Location	Description of signal and debug statement method	Expected outputs.
		
		
		
		


 

TA Scoring Sheet
Student Name: ________________________________________

TA Name: ________________________________________

Due Date: _________________________________________

Date Demonstrated: _________________________________

Points Awarded	What Evaluator is Looking For	Possible Points
	I  Diagrams, flowchart, and/or pseudocode 	15
	•	Level 1 Block diagram	5
	•	Inputs and outputs and testpoints clearly labeled?	5
	•	Is diagram sufficiently detailed and correct?	5
	II  Inputs	15
	•	Are all inputs from block diagram and schematic listed and are values backed up by measured data?	10
	•	Are inputs measured and graphed/tabulated?	5
	III  Outputs	15
	•	Are outputs from block diagram and schematic listed and are values backed up by measured data?	10
	•	Are outputs measured and graphed/tabulated?	5
	IV  Test points	15
	•	Are test points from block diagram and schematic listed and are values backed up by measured data?	10
	•	Are “test points” / “dummy function” graphs/ values given in a manner they can be used for system debugging? Software execution times listed?	5
	Overall:  System Works	40
	Does the system function as it is supposed to?	20
	Does the student have a clear path to correct/improve this block?	10
	Is the student knowledgeable about their project?	10
_____/100	Overall Evaluation	100

Comments:

Section 1


















Section 2 Hardware & Software Inputs/Outputs
Input Name	Description of Signal	Expected Range
ISR	Acts as an external hardware interrupt, for prototyping purposes the main loop is empty. The program is ran in an interrupt service routine implemented by the external interrupt on rising edge. Allocated pin for ISR is TTL therefore requiring a minimum of 2.2 volts for a logic high input.	0-5VDC
		
		
		






Function Name	Description	Input Parameters	Return Value
ReadMotion	Declares 3 local unsigned short int variables (resultx, resulty, and resultz)Continuously calls ADCREAD while Pbutton is held (where Pbutton is the external hardware that triggered the interrupt) Leds flash while Pbutton is held to indicate program position to the user	void	void
ADCREAD	Used in a simple form to emulate the accelerometer reading, while the pushbutton is held this function is repeatedly called and updates the local variables resultx, resulty, and resultz	void	Unsigned short int
GetMotion	Function is called after the Pbutton is released, GetMotion takes local variables resultx, resulty, and resultz, performs a rudimentary comparator statement and returns a variable “motion” of char type to send to IRtransmit	Unsigned short Int x, unsigned short int y, unsigned short int z	char
IRtransmit	used to emulate lab partner’s function, takes the char type value generated from the GetMotion function, does a simple compare statement and turns on an LED to indicate to user for program position. Last function called before ending the ReadMotion function and exiting the ISR	char	void
ISR	Uses mc8 compiler keyword “interrupt” for configuration, in the ISR the INT1F flag bit is polled, if true then ReadMotion is called	void	void














TA Scoring Sheet
Student Name: ________________________________________

TA Name: ________________________________________

Due Date: _________________________________________

Date Demonstrated: _________________________________

Points Awarded	What Evaluator is Looking For	Possible Points
	I  Diagrams, flowchart, and/or pseudocode 	15
	•	Level 1 Block diagram	5
	•	Inputs and outputs and testpoints clearly labeled?	5
	•	Is diagram sufficiently detailed and correct?	5
	II  Inputs	15
	•	Are all inputs from block diagram and schematic listed and are values backed up by measured data?	10
	•	Are inputs measured and graphed/tabulated?	5
	III  Outputs	15
	•	Are outputs from block diagram and schematic listed and are values backed up by measured data?	10
	•	Are outputs measured and graphed/tabulated?	5
	IV  Test points	15
	•	Are test points from block diagram and schematic listed and are values backed up by measured data?	10
	•	Are “test points” / “dummy function” graphs/ values given in a manner they can be used for system debugging? Software execution times listed?	5
	Overall:  System Works	40
	Does the system function as it is supposed to?	20
	Does the student have a clear path to correct/improve this block?	10
	Is the student knowledgeable about their project?	10
_____/100	Overall Evaluation	100

Comments:

