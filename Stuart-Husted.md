![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/HustedResearch/Hu.Title.JPG)  

##Block Diagram
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/HustedResearch/Hu.block.JPG)

**Project Requirements:**  
•	Control loop must run continuously until acted upon by another logic block.   
•	Flow must be maintained between separate logic blocks.  
  
**Preliminary Considerations:**  
•	CPU cycles and the power consumption associated with them.  
•	Which methods are best suited for handling which I/O operations.  
•	What programming language will be used in conjunction with MPLAB.  




   
##Programming Languages  
**Primary Approach: C Programming (Mainly Utilized)**  
*Research:*  
•	C is a high-level language, but can handle low level activities.  
•	C language utilizes pointers instead of objects.  
•	Would allow each individual section of logic to manipulate the registers in the Microcontroller.  
•	C programs translate into an assembly file.  
•	Many of the PIC microcontrollers have a C Compiler optimized architecture/instruction set.  
•	Focuses on usability over optimal efficiency.  
•	Easier to read, maintain, and organize than Assembly.  

**Secondary Approach: Assembly Programming (Utilized When Necessary)**  
*Research:*  
•	Some low-level tasks are better implemented in assembly, or can only be implemented in assembly language.  
•	More useful for time-critical or real-time processes.  
  
**Data Sources**  
https://en.wikibooks.org/wiki/Embedded_Systems/Mixed_C_and_Assembly_Programming 
https://docs.google.com/presentation/d/15aafv1wNq1YWRbNaOUKQrMHsCOc4lkhq8rAZMSfQX5U/edit?pref=2&pli=1#slide=id.i22 
http://www.personal.rdg.ac.uk/~stsgrimb/teaching/programming_pic_microcontrollers.pdf 
http://learn.mikroe.com/ebooks/piccprogramming/ 





 
##Control Logic Handling

**Primary Approach: Interrupt Oriented Approach (with a little poll)**  
 ![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/HustedResearch/Hu.Flow1.png) 
  
*Research:*  
•	The CPU is always considered “free” whenever it is not servicing any interrupts.  
•	If and when an external device (i.e. Motion Switch) is ready and needs to be addressed, it informs the CPU by sending an interrupt signal.  
•	The CPU halts its current task execution, and saves the current context by pushing all temporary variables (program counter) into stack.  
•	The Interrupt Service Routine (ISR) completes whatever task is necessary, saving all important data to the associated global variables.  
•	After the ISR is complete, all temporary variables relevant to the original task execution are pulled out of the stack. This is referred to as Constructing Context.  
•	The CPU is then “free” to continue whatever process it was originally executing.  
  
*PIC18F26K22 Considerations:*    
For every Interrupt, there is a fixed memory location that holds the address of the Interrupt Service Routine (ISR) associated with it. When an interrupt occurs, the CPU jumps to this address. In our PIC18, we have two vectors associated with interrupts; high priority and low priority.  
•	High Priority Interrupt Vector (0008h)  
•	Low Priority Interrupt Vector (0018h)  
*Note: A high priority interrupt event will interrupt a low priority even that may be in progress. In addition, ISR software should not disable interrupts at the beginning of its operation or enable them at the end. Which interrupts are allowed to run are controlled by the bits associated with that source.  
Within the PIC18, There are 19 registers that are used to control interrupt operation.  
•  INTCON, INTCON2, INTCON3 – Interrupt Control Registers  
•  PIR1, PIR2, PIR3, PIR4, PIR5 – Peripheral Interrupt Request Registers  
•  PIE1, PIE2, PIE3, PIE4, PIE5 – Peripheral Interrupt Enable Registers   
•  IPR1, IPR2, IPR3, IPR4, IPR5 – Interrupt Priority Registers  
•  RCON – Reset Control Register  
  
The datasheet also recommends that the microchip header files supplied with MPLAB IDE are used for the symbolic bit names in these registers. This would allow the assembler/compiler to automatically take care of the placement of these bits within the specified register.  
  
Interrupt Sources generally have three bits to control their operation:  
1.	Flag Bit- indicates that an interrupt event occurred.  
2.	Enable Bit- Allows program execution to branch to the interrupt vector address when the flag bit is set.  
3.	Priority Bit- Select High or low.  
  
**Alternative Approach: Polling Oriented Approach (Rejected)**  
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/HustedResearch/hu.flow2.png)
  
*Research:*   
•	Host (Control Logic) repeatedly monitors devices continuously, looking for a service request flag.  
•	Whenever it sees a request, it serves the device and then keeps polling.  
•	The CPU is always “busy” with polling.  
  
When polling, the microcontroller essentially “accesses” the device and asks for the information it needs for processing. When Polling, any external devices are not considered independent systems. This is due to only the microcontroller being entitled to obtain access to the information it needs.  
  
##Substantiation:  
When making the decision for which approach to approve, the following considerations were taken into account.  

**Interrupt Oriented:**The normal execution of the control logic is interrupted when an event occurs  
Pros:  
o	The processor resources are only used when necessary.  
o	Allows for prioritizing of different logic blocks.  
o	User can enable the required interrupts at a given point in program flow.  
Cons:  
o	Program execution is interrupted in a non-deterministic manner.  

**Polling Oriented:** Continuously polls for a change of value in IO.  
Cons:   
o	If the value of the IO did not change, then the poll was unnecessary.  
o	Very High CPU usage.  
o	The Reaction time of the system depends on the number of IOs.  
  
An Interrupt oriented approach was selected over a polling oriented approach. The polling oriented approach results in a much higher CPU usage as polls continuously run for each system. This drives up power consumption due to the CPU cycles wasted without any change to IO. Since the Arcane Testudo will be battery operated and contain many different systems, power consumption should always be a consideration. The reaction time of the shield is also affected negatively compared to an Interrupt oriented approach, where programs only execute when they are necessary.  

###Program Memory Map and Stack for PIC18(L)F2XK22 
 
![](https://github.com/cherwa/ECEN-4013-Spring-2016-ElementalShield/blob/HustedResearch/Hu.Pic.png) 
  
Data Sources   
http://www.foxytronics.com/learn/microcontrollers/pic18/pic18-interrupts   
http://extremeelectronics.co.in/microchip-pic-tutorials/introduction-to-pic-interrupts-and-their-handling-in-c/ 
http://ww1.microchip.com/downloads/en/DeviceDoc/41412F.pdf 
http://users.ece.utexas.edu/~valvano/Volume1/E-Book/C12_Interrupts.htm 
http://www6.in.tum.de/pub/Main/TeachingWs2013MSE/Interruptvs.Polling.pdf 
http://embedded-lab.com/blog/lab-16-understanding-interrupts/ 
http://www.microcontrollerboard.com/pic_interrupt.html 
http://www.electronics-base.com/index.php/useful-info/software-related/90-polling-vs-interrupt 






