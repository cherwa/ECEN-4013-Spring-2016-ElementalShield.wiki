![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.Title.JPG)

#Packaging

**Requirements:**   
  
•	Being a shield it should reasonably resemble an arm mounted shield.   
•	Should be light weight (easily carried on one arm) and durable in design.   
•	Should be usable by both left and right handed users.   
•	Dimensions: should not exceed 2 square feet in area and 1.5 inches in thickness.  


**Primary Choice:**
  
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.Shield.JPG)        
                   SCUTUM SHIELD [FIG.1]  
  
•	The shield will be made using wood with 1 1/2” thickness  
•	The box will be 3D printed

Component Box And Placement on Shield  
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.Component.JPG)![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.Shield3D.JPG)
  
  
**Secondary choice:**

 ![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.Shield2.JPG)  
         SPARTAN SHIELD[FIG.2]

**Data Sources**

[FIG.1] "List Of Top Roman Shields Scutum Images." Top Roman Shields Scutum Images for Pinterest. N.p., n.d. Web. 14 Feb. 2016.  
[FIG.2] "Work Concept Collection." Pinterest. N.p., n.d. Web. 14 Feb. 2016.  

  
  
#Power  


**Block Details:** 

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerBlock.png)
  
**Project requirements:**  
•	The shield must be internally powered   
•	The device must be rechargeable easily   
•	The power supply should be able to power the entire unit through at least 2 hours of game play  

###Battery Pack

**Requirements:**
Electronics will draw a maximum approx. to 4000mA at 5V

**Datasheet:**

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerTable.JPG)  

**Primary Choice:**  	
•	Trustfire 26650   
•	Datasheet [1] 

**Secondary Choice:**  
•	FocusPro 18650  

**Third Choice:**  
•	Sunnice 18650  
 
[Table 1]  
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerTable2.png)  

**Summary:**  

•	Li-ion has high energy density  
•	Li-ion has relatively low self-discharge. The self-discharge is less than half that of nickel-based batteries  
•	Li-ion is cheaper than LiPo. Has less cost-to-energy ratio than LiPo  
•	Li-ion will give us sufficient mAh of running time for the shield components   


**Packaging:**

![]( https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.BatteryCase.png)

###Charger  
  
**Requirements:**  
•	Must be able to provide constant 8.4V and 0.7C current  
  
**Primary Choice:**  
•	Smarth charger 1.2A  
•	Datasheet[2]  

**Secondary Choice:**  
•	Smart charger 0.7A  

###Voltage Regulator 5V  

**Requirements:**  
•	Must be able to provide constant 5V and approx. 4000mAh of current  
•	Must be a buck-boost regulator  
  
**Datasheet:**  
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerTable3.JPG)

**Primary Choice:**  
•	LT8613   
•	Datasheet[3] 
  
**Secondary Choice:**  
•	LT3724  

**Third Choice:**  
•	LT1573  
 
**Summary:**  
  
•	Non-linear regulators have the function advantages of stepping up (boost), stepping down (buck).  
•	Buck-boost regulators have higher efficiency. They waste less heat thank linear regulators.  
•	Circuitry is more complex, usually requiring inductor, diode, multiple resistors and filter caps.  

**Circuit:**
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerSchematic.png)  
  
###Voltage Regulator 3V

**Requirements:**  
•	Must be able to provide constant 3V and approx. 1000mAh of current  
•	Must be a buck-boost regulator  

**Datasheet:**  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerTable4.JPG)  
  
**Primary Choice:**  
•	LTC3115-1  
•	Datasheet[4]  

**Secondary Choice:**

•	TPS63060


**Summary:**  

•	Non-linear regulators have the function advantages of stepping up (boost), stepping down (buck).  
•	Buck-boost regulators have higher efficiency. They waste less heat thank linear regulators.  
•	Circuitry is more complex, usually requiring inductor, diode, multiple resistors and filter caps.  


**Circuit:**

![]( https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerScehmatic2.png)  
  
###Voltage Battery Meter:

**Requirements:**  
•	Must be low power consumption  
•	Must be able to show and visually warn about battery level  
  
**Datasheet:**  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerTable5.JPG)  
  
**Primary Choice:**  
•	LM324DT   
•	Datasheet [4]  

**Secondary Choice:**    
•	LM339  

**Summary:**  

•	We learned about the comparator circuit on our methods class.
•	Because of the job required to perform, the comparator circuit is the best option.

**Circuit:**  

![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/master/P.PowerScehmatic3.png)  
  
•	The Zener diode is the voltage reference  
•	R1-R7 set the various fixed voltage levels  
•	R2 and R8 work as voltage divider to reduce battery voltage by any factor desired  
  
**Data Sources**  
  
[1] "2 Pcs Trustfire 26650 3.7v 5000mah Lithium Li-ion Rechargeable Battery." - Basic Handheld Flashlights. N.p., n.d. Web. 21 Feb. 2016.  
[2] "LM350T/NOPB Texas Instruments | Mouser." Mouser Electronics. N.p., n.d. Web. 21 Feb. 2016.   
[3] "LT8613 - 42V, 6A Synchronous Step-Down Regulator with Current Sense and 3μA Quiescent Current." - Linear Technology. N.p., n.d. Web. 21 Feb. 2016.   
[4] "LM324DT STMicroelectronics | Mouser." Mouser Electronics. N.p., n.d. Web. 13 Feb. 2016.  
[Table 1] "BatterySpace.com/AA Portable Power Corp. Tel: 510-525-2328." BatterySpace.com/AA Portable Power Corp. Tel: 510-525-2328. N.p., n.d. Web. 22 Feb. 2016.  




