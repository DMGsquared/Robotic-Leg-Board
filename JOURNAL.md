# What is this?
This is the journal entries for HackClub Fabricate. 

## Journal entry 1 (12/1)
### Initial Planning
I decided to start with power distribution since it is the base on which I'll be designing the rest of the board on. Since I need both 48v and 3.3v, for the actuators and the logic circuit, respectively, I decided to tackle that by finding a buck converter that could intake 48v and drop it to 3.3v. However, while doing the research, I learned about power surges in high voltage systems that could result in quick degradation of my board. To combat this I decided to implement a hot swap chip to limit inrush current. The chip also gave me the ability to have voltage fail safes in place that could quickly stop the circuit through the mosfet. I also found a chip to monitor the current. 
### Schematic design
So I landed on the LM5069 hot swap chip and INA228AIDGSR for the current monitoring, but I wasn't able to find a 48v -> 3.3v buck converter with the stability and safety that I wanted. So I decided to have a two part system with a 48v -> 5v buck converter, LMR38020SDDAR, and a 5v -> 3.3v voltage regulator, AP2112K-3.3TRG1. I have the finished schematic below. 
### Challenges & Solutions
I had a some issues figuring out to properly organize the schematic since it is my first time dealing with such a complex system, but hierarchical sheets in KICAD are pretty goated. Additionally, many of the chips use resistor values to physically "program" the chip, which required slogging through the many pages of documentation to find out what formula the chip uses. For example, the hot swap chip uses R1-R4 to program the max and min voltage limits. Definitely had to refresh a little bit on circuit math, but I got through it. 


<img width="2480" height="1748" alt="image" src="https://github.com/user-attachments/assets/f5ff2079-f524-4e37-ad2f-68ce4cb32044" />
