![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.Title.JPG)  

##Bluetooth

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.BTBlock.JPG)  


Block Details:  

Connect to the Bluetooth system. Receive initial MIRP 2.0 packets to begin. Receive logic from the PIC microcontroller. Update the Mage 2.0 system.    
  
**Flow Chart**

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.BTFlow.JPG)
  
**Inputs and outputs**

All inputs and outputs are Mirp 2.o packets to the mage system and to the pic microcontroller.

**Part Comparison**
							
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.Table1.JPG)															
  
Note: The HC-05 will need a level shifter IC to communicate with the PIC microcontroller. The HC-05 can only receive I/O at up to 3.6V but 3.3V is recommended. The second level shifter is cheaper but it’s coming from China. 								
								
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.Table1.JPG) 


**Data Sources/ Data Sheets**

http://microcontrollerslab.com/bluetooth-module-interfacing-pic-microcontrollers/  
https://vshamu.wordpress.com/tag/uart-bluetooth-module-interfacing-with-microcontroller/  
http://www.microchip.com/ParamChartSearch/Chart.aspx?branchID=12094  
http://www.mouser.com/new/microchip/rovingnetworks-RN41-RN42-Bluetooth/  

##Haptic Feedback

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.HapticBlock.JPG)
		
Block Details:  
  
The PIC controls the logic and plays Haptic alert when appropriate. Alerts are at initialization, any Hit/spell received, Magic Attack, and death/End game. 

**Flow Chart**
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.HapticFlow.png)  
  
**Inputs**  
All Inputs come from the PIC micro controller as a digital out to vibrate at the appropriate time. 

**Parts Comparison**
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.HapticTable.JPG)
   
**Data Sources/Data Sheets**

http://elm-chan.org/works/sd8p/report.html  
http://nerdclub-uk.blogspot.com/2012/10/playing-audio-with-pic-16f1825.html  
http://www.ebay.com/itm/10-pcs-Pager-and-Cell-Phone-Mobile-Coin-Flat-Vibrating-Micro-Motor-DC-3V-8mm-/261527794855?hash=item3ce44574a7:g:FY4AAOSwwNVTvQJC  
http://www.banggood.com/DC1_5V-3V-Coin-Flat-Vibrating-Micro-Motor-10x2_7mm-For-Pager-and-Electronic-Devices-p-978291.html  	http://www.mouser.com/ProductDetail/Parallax/28821/?qs=sGAEpiMZZMsv3%2fxVbQiciD2XahQ7lqLvcbiE4XVIbwo%3d  
http://www.digikey.com/product-detail/en/seeed-technology-ltd/316040001/1597-1244-ND/5487672  


##Audio Player  
  
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.AudioBlock.JPG)  
  
Block Details: 

The PIC controls the logic and plays an audio alert when appropriate. Alerts are at initialization, any Hit/spell received, Magic Attack, and death/End game. 
  
**Flow Chart**

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.AudioFlow.JPG)

**Inputs/Outputs**  
Receives input logic from the PIC Microcontroller to the Adafruit FX mini sound board. The sound board sends an analog audio signal to the LM386 audio amplifier to the speakers. 

**Parts Comparison**  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.ATable1.JPG)  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.ATable2.JPG)

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.ATable3.JPG)

The LM386 has plenty of gain at a good price. It has also been used in other MAGE audio circuits and has worked. 

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/K.ATable4.JPG)

The PIC will control the track logic sending a digital signal to the sound board of when to play a track. The sound board controls playback and converts the digital information to an analog audio signal to be amplified by the LM386 to have sufficient enough power for the 8 Ω speakers. The 2 MB’s of storage is more than enough storage than enough than we need. 

**Date Sources/Data Sheets**  
  
http://elm-chan.org/works/sd8p/report.html  
http://embedded-lab.com/blog/lm386-based-stereo-audio-amplifier-with-digital-volume-control/  
https://www.adafruit.com/products/2342  
http://www.mouser.com/ds/2/451/SOMO-II_datasheet_R_1_2-771163.pdf  
https://github.com/cherwa/ECEN-4013-Fall-2015-E-Bow/wiki/Audio-Research  
http://www.mouser.com/ds/2/334/AS01508MR-R-17390.pdf  
