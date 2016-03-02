Block Details: 

The PIC controls the logic and plays Haptic alert when appropriate. Alerts are at initialization, any Hit/spell received, Magic Attack, and death/End game. 
                                                                                                                         





		                                                                                       
                            Digital                                                                                                                                   
 
Section 1: Flow Chart/code (PRIMARY)
 









Section 3:
All Inputs come from the PIC micro controller as a digital out to vibrate at the appropriate time. 




Section 4: YOUR SUMMARY 
 
Choice	Part Number/
Make	Name	Rated Voltage	Operating Voltage	Rated rotor speed	Rated Current	Size	Price
2	Seeed Technology 
316040001
	Mini Vibration Motor 	3 V	2.5 V -3.5 V	Unlisted	Unlisted	2 mm 	$1.20
1	Parallax
28821
	Vibration Motor Flat Coin	3 V	2.7 V-3.3 V	9000RPM	90mA	10mm X 2.7 mm- high	$3.99
3	Speed_Mart	Coin Flat Vibrating Motor	3V DC	2.4V - 4V DC	12k+2500RPM	70mA	8mm X 3.1mm-high	$0.74 
4	Banggoog	 Coin Flat Vibrating Micro Motor	1.5V-3V DC	.5V-3V  DC	4000 RPM	50mA- 100mA	10mm X 2.7 mm-high	$1.85 

	

		
	
									
									
									
									
	3		        4           	     	            1				
									


 
SECTION 5: DATA SOURCES/ DATA SHEETS

Type of datasource		Using in Protoype?
website	http://elm-chan.org/works/sd8p/report.html	Yes / No
website	http://nerdclub-uk.blogspot.com/2012/10/playing-audio-with-pic-16f1825.html	Yes / No
website	http://www.ebay.com/itm/10-pcs-Pager-and-Cell-Phone-Mobile-Coin-Flat-Vibrating-Micro-Motor-DC-3V-8mm-/261527794855?hash=item3ce44574a7:g:FY4AAOSwwNVTvQJC	Yes / No
Website	http://www.banggood.com/DC1_5V-3V-Coin-Flat-Vibrating-Micro-Motor-10x2_7mm-For-Pager-and-Electronic-Devices-p-978291.html	Yes / No
Website	http://www.mouser.com/ProductDetail/Parallax/28821/?qs=sGAEpiMZZMsv3%2fxVbQiciD2XahQ7lqLvcbiE4XVIbwo%3d
	Yes / No
Website	http://www.digikey.com/product-detail/en/seeed-technology-ltd/316040001/1597-1244-ND/5487672	Yes / No
		Yes / No
		Yes / No
		Yes / No
		Yes / No
		Yes / No




































Block Details: 

Connect to the Bluetooth system. Receive initial MIRP 2.0 packets to begin. Receive logic from the PIC microcontroller. Update the Mage 2.0 system.  
Section 1: Flow Chart/code (PRIMARY)





















	




                                                                     Yes


                                                                                               
                                                                              No









Section 3: Inputs and outputs

All inputs and outputs are Mirp 2.o packets to the mage system and to the pic microcontroller

Section 4: YOUR SUMMARY 
							
								
Name	Class	Support	Data Rate	I/O Voltage	Radio	Supply Voltage	Price
HC-05	2	UART,SPP	3Mbps	1.8-3.6V	2.4 GHz	3.3V	$4.00 
RN-42HCI-I/RM	2	UART,HCI	3Mbps	0.2 - 5V	2.4 GHz	3.0-3.6 V	$16.99 
								
								
								
Note: The HC-05 will need a level shifter IC to communicate with the PIC microcontroller. The HC-05 can only receive I/O at up to 3.6V but 3.3V is recommended. The second level shifter is cheaper but it’s coming from China. 								
								

	Name	Range	Frequency	Max Input	Price
1	74LVC245	1.5V - 3.6V	10MHz	5.5 V	$1.50 
2	 Bi-directional Logic Level Converter Module	3.3V to 5V	?	5V	$0.99 












SECTION 5: DATA SOURCES/ DATA SHEETS

Type of datasource		Using in Protoype?
Website	http://microcontrollerslab.com/bluetooth-module-interfacing-pic-microcontrollers/	Yes / No
Website	https://vshamu.wordpress.com/tag/uart-bluetooth-module-interfacing-with-microcontroller/	Yes / No
DataSheets	http://www.microchip.com/ParamChartSearch/Chart.aspx?branchID=12094	Yes / No
Part	http://www.mouser.com/new/microchip/rovingnetworks-RN41-RN42-Bluetooth/	Yes / No
website	http://www.mouser.com/new/microchip/rovingnetworks-RN41-RN42-Bluetooth/	Yes / No
		Yes / No
		

Block Details: 

The PIC controls the logic and plays an audio alert when appropriate. Alerts are at initialization, any Hit/spell received, Magic Attack, and death/End game. 
 
                                   Section 1: Flow Chart/code (PRIMARY)



No                                          
 
         


                           Yes
           
                                               
                                            
                        


                                            No                              
                                           	
	

                                                                                                                                                   
                          Yes
                                    
                                                 

	


                                 No




                 Yes

	




                         Yes                            
                         

                 
                No
  No
                                           Yes

Section 2:
Receives input logic from the PIC Microcontroller to the Adafruit FX mini sound board. The sound board sends an analog audio signal to the LM386 audio amplifier to the speakers. 


Option 1	 	 
Adafruit Audio FX Mini Sound Board - WAV/OGG Trigger 	 	 
 	 	 
Baud Rate 9600	 	 
Contol over UART	 	 
Memory 2GB	(About 200 songs)	 
Price 	$14.95 	 
Size 1.5" x 0.9"	 	 
3.3V - 5V DC Operating Range	 3.0V – 5.5V DC	 
Frequency Support	 8kHz - 44.1kHz	 
Built-in Mass USB Storage 2GB	 	 
		
Option 2	 	 
Somo 2 Audio Sound Module	 	 
 	 	 
Baud Rate 	 9600	 
Control 	 UART 	 
Memory 32GB	(About 8000 songs)	 
Price 	$25.00	 
Size 	 0.8" x 0.8"	 
Operating Range	 3.3V - 5V DC	 
Frequency Support 	 8kHz - 48kHz	 
On-board Micro SD card adapter	 	 

Brand	Model	Gain	Supply Voltage	Preconfigured?	Price
National Semi	LM356N	20--200	4V - 12V	No	$0.43 
Adafruit	PAM8302A	22.5- 25.5	2V-5.5V	Yes	$3.95 

The LM386 has plenty of gain at a good price. It has also been used in other MAGE audio circuits and has worked. 

 	 	Power	Diameter	Impedance	Price	Frequency
PIU	665-AS01508MRR	1.2 W	15mm	8Ω	$4.15 	900-12k
Adafruit	PAM8302A	0.2	28mm	8Ω	$1.85 	F0-11k



Section 3: YOUR SUMMARY 

The PIC will control the track logic sending a digital signal to the sound board of when to play a track. The sound board controls playback and converts the digital information to an analog audio signal to be amplified by the LM386 to have sufficient enough power for the 8 Ω speakers. The 2 MB’s of storage is more than enough storage than enough than we need. 


							
								
								
								
								
								
								
SECTION 4: DATA SOURCES/ DATA SHEETS


Type of datasource		Using in Protoype?
website	http://elm-chan.org/works/sd8p/report.html	Yes / No
website		Yes / No
website	http://embedded-lab.com/blog/lm386-based-stereo-audio-amplifier-with-digital-volume-control/	Yes / No
Website	https://www.adafruit.com/products/2342	Yes / No
datasheet	http://www.mouser.com/ds/2/451/SOMO-II_datasheet_R_1_2-771163.pdf	Yes / No
Website	https://github.com/cherwa/ECEN-4013-Fall-2015-E-Bow/wiki/Audio-Research	Yes / No
Website	http://www.mouser.com/ds/2/334/AS01508MR-R-17390.pdf	Yes / No
		Yes / No
		Yes / No
		Yes / No
		Yes / No







