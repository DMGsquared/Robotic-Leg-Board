---
Title: "Custom Controller PCB for Robotic Leg"
github: ""
description: "Custom 4 layer PCB for the control of my Robotic leg. It will have all necessary sensors and a central MCU chip (STM32 series) integrated into the board. It will be used for the control and operation of my actuators on my 7 DOF robotic leg. It will have an IMU and integrated voltage and current monitoring. "
created_at: "2026-12-01"
total_time: "19h 36m"
---
# ABOUT THIS
This is a journal documenting my process completing this board. Made for HackClub Fabricate. 

# December 1, 2026: Laid out the schematic for the power section of my board

### Initial Planning
I decided to start with power distribution since it is the base on which I'll be designing the rest of the board on. Since I need both 48v and 3.3v, for the actuators and the logic circuit, respectively, I decided to tackle that by finding a buck converter that could intake 48v and drop it to 3.3v. However, while doing the research, I learned about power surges in high voltage systems that could result in quick degradation of my board. To combat this I decided to implement a hot swap chip to limit inrush current. The chip also gave me the ability to have voltage fail safes in place that could quickly stop the circuit through the mosfet. I also found a chip to monitor the current. 
### Schematic design
So I landed on the LM5069 hot swap chip and INA228AIDGSR for the current monitoring, but I wasn't able to find a 48v -> 3.3v buck converter with the stability and safety that I wanted. So I decided to have a two part system with a 48v -> 5v buck converter, LMR38020SDDAR, and a 5v -> 3.3v voltage regulator, AP2112K-3.3TRG1. I have the finished schematic below. 
### Challenges & Solutions
I had a some issues figuring out to properly organize the schematic since it is my first time dealing with such a complex system, but hierarchical sheets in KICAD are pretty goated. Additionally, many of the chips use resistor values to physically "program" the chip, which required slogging through the many pages of documentation to find out what formula the chip uses. For example, the hot swap chip uses R1-R4 to program the max and min voltage limits. Definitely had to refresh a little bit on circuit math, but I got through it.

![](https://fabricate.hackclub-assets.com/f7c707028921ea7a37e39064925a3b4db7fd9c6a22d1bd0ba70323dcc845bcfc/image-png/Screenshot%202026-12-01%20180126.png)

**Total time spent: 5h 36m**

# December 4, 2026: Started the logic programming

### Initial Research
Did some research into the logic circuit, specifically on the chip that I'll be using. I knew that I would be using a STM32 chip, but not what the specific model. After looking online I wanted to use the STM32H723VGT6 , but checking different distributors they were all out of stock. So, I decided on getting the same model just with more pinouts, STM32H723ZGT6. 

### Using STM32CUBEMX
So for the chip itself, you have to decide what each pin does, since each one can perform multiple functions. This is done using to STM32CUBEMX software that allows you to select the function of each pin on the chip and then generate firmware for it so that the chip is configured correctly on your board. I have decided on using 3 CANBUS, which takes 6 pins, 2 SPI, which take 8 pins, and 1 I2C rail, which takes 3 pins, though I could add an interrupt. I might increase the amount of SPI if I add more sensors/peripheral devices. 

### Issues
Going into it the STM32CubeMX software definitely isn't easy to figure out. I had a hard time getting into the flow of it because of how many different functions each pin could perform and what an optimal pin configuration would be for routing. I sometimes would use pins that I would realize need to be used for another protocol which meant reconfiguring the pins. 

### Interesting thing I learned
Turns out the STM32 chip names tell you a lot about the chip itself. For example, on my chip, STM32H723ZGT6, The first letter after STM32, so H for me, tells you the general line of the chip; the number after, so for me 7, tells you the amount of cores; the next two numbers, so 23 for me, tells you the subline of the general line; the next letter, so Z for me, tells you the pin count; the next letter , so G for me, tells you the flash memory amount; the next letter, so T for me, tells you the package design; and the last number, so 6 for me, tells you the operating temperature range. That's also why the initial chip I picked, STM32H723VGT6, only differs by one letter from the chip I am using now, STM32H723ZGT6. 


![](https://fabricate.hackclub-assets.com/9744bafacfd0feb94a118a3776852c9bee0dae290eaff3698f12d7d7e6364d8e/image-png/image.png)

**Total time spent: 2h**

# December 14, 2026: Started Logic Circuitry 

# Logic Circuit
The logic circuit is very important because it manages all of the sensors and does the low level control to my board. It needs to both interface with the motor drivers which use CAN and with my computer through USB. 

The sensors I will be using are an IMU, current, and voltage sensor. There will also an SD Card writer, which will be used to log data as a backup to the serial communication between my computer and the board. 

## Initial planning
I spent some time finishing the pinouts on STM32CUBEMX and should be done (t least until I inevitably realize I forgot something). Then it was just wiring on the schematic and figuring out what peripheral chips I should use. The STM32 needs to have some external crystals to act as a clock for the operations which needs to run at 25MHZ, and a bunch of decoupling capacitors and a few bulk caps. 

## Wiring 
For the most part when I was plotting on STM32CubeMX I tried to make sure to choose pins to group peripherals together to minimize trace length and interference. I had to make sure that all of the protocols I use had to be set in the pinouts and didn't conflict. I decided to make this a separate sheet in a hierarchical structure in KiCad. 

I wired all of the power and ground pins, adding decoupling caps. I also wired up all of the special pins such as the bootloader pin, the external clock pins, and the analog ref voltage pin. I'll finish all the GPIO pins and external sensors such as CANBUS later. 

## Interesting Fact
STM32 chips are split into different registers, and grouping pins that are internally connected to the same register by function can improve the speed of your program. 

![](https://fabricate.hackclub-assets.com/d99ed0312dd6d8b5f126a1f289c876297980c43eb07e1eebe7aa0d457691e1bc/image-png/image.png)

![](https://fabricate.hackclub-assets.com/138122fa4a0edaa563ed6c875a6b6d75ecafa9010887f4c095c438f571bc4116/image-png/image.png)

**Total time spent: 3h 30m**

# December 16, 2026: Finished the Logic Circuit 

### Logic Updates
Alright, so I don't know if I mentioned it last journal, but I will be using USB 2.0 with a C type connector. I also decided to include a uart header just in case USB doesn't work or some other issue. I had to redo a bit of my power circuit because the current draw was too much for my current system (get it current vs current). I also wanted to be able to power the logic using the USBC wire from my computer, so I added functionality to that. It'll allow me to bench test easier and test code without having to worry about dealing with 48 volts. 

### Wiring and Stuff
So I added the BMI088 IMU and wired that up to SPI4 on the STM32 chip. The interesting thing about it is that the IMU is technically two chips in one package (Accelerometer and Gyroscope), so it uses two chip select(CS) wires, one for each "chip". This means I'll have to do the CS manually using just regular GPIO output pins. It also has interrupts pins which I wired up to be able to have the IMU poll the MCU. 

For the SD CARD, the STM32H7 chip family (and I think most of their other models too) have built in SDMMC protocol, so I didn't need to get a dedicated chip for that. I am using a Molex connector connected to the SDMMC2 pins. 
__Interesting Fact__
I also had to add a USBC 2.0 receptacle. At first I was confused on why there were double the amount of pins on the receptacle compared to the connector, but turns out the doubling up of pins allows for the omnidirectionality of the connector. I did not know that half of the pins on the receptacle are just redundant. I always thought that the pads on both sides were there for double the info ig. 

### Some Considerations
A really important part of selecting which pins do what on my chip is for easier routing and shorter traces. With such a complex design, and so many pinouts it was really important for me to consider where each peripheral was gonna sit and what pins to use.

I'll probably reorganize my sheets a bit to make it more orderly, and there's a good chance I missed something so I'll have to check.  

![](https://fabricate.hackclub-assets.com/59d239dcd5609b7534460f07593d4f019f94b6ba9765439907a1780c5fefe5b5/image-png/image.png)
![](https://fabricate.hackclub-assets.com/3a6b8af68d81d556148d4907d9923979bcf752b657b721269aab884de16b264b/image-png/image.png)

**Total time spent: 4h 30m**

# December 19, 2026: Debugging and Finalizing my Schematic

### Calculating values and assigning footprints
I can't lie, I thought I was ready to move on to placing and routing the PCB, but I completely forgot about the fact that I need to calculate and check all the resistor values. A lot of the chips use potential divides to assign the values that the chip needs, forgoing the need for firmware to be written onto the chip by me. But this also means I have to figure out the formula that is used by the manufacturer and then calculate the values for my own board. 

Assigning footprints was also somewhat annoying, but it wasn't that bad because the majority just used standard EIA SMDfootprints (all the resistors and ceramic caps). Interestingly enough, despite metric being widely used trace widths and other PCB design factors, the naming convetions for EIA footprints is still based on imperial. 0201, 0402, etc are all based on inches. 

I also finished up the schematic for the motor connectors, which was relatively simple. 

### Debugging/Final Check
To make sure that I didn't end up realizing I made a mistake that completely ruins my board after sending the board to manufacturing, I rechecked all the datasheets for the chips and cross refences the values. I also use AI to catch any mistakes that I might of overlooked such as forgetting to put a capacitor value. 
So I ended up missing a lot of things. I had to add some bulk capacitators to the outputs of my buck converters which I just took from the datasheets. I had to add some resistors that I completely missed from the datasheets (IDK what happened). 
### Final Overview of schematic
The final schematic uses a hot-swap controller chip and a current and voltage monitoring chip. For the logic power a 2 stage buck converter system is used. A chip was also added to switch between battery power and USBC power. 
The logic circuit uses an STM32 Chip with 3 different connectors: SDCARD USBC and UART bare pins. It also has an IMU and 3 CAN chips for TX/RX. 
![](https://fabricate.hackclub-assets.com/f6fceb5ad9c01016c75d1659de645197a0b5d20a5175dc1ed2b2d84096ad3ba4/image-png/image.png)
![](https://fabricate.hackclub-assets.com/17ebbf3017ab053c765fd51222eb6c7a7de68e635216dde9730c078183ca10ee/image-png/image.png)
![](https://fabricate.hackclub-assets.com/299dc3438455af31b7b55113cf49059d26eb21437c9b0a71b36d9bf85b95cfdd/image-png/image.png)

**Total time spent: 4h**
