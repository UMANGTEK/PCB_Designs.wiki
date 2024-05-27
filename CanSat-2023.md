This PCB was designed for the CANSAT competition 2023. This is my first ever design of PCB which is completely designed by me me and was used on the actual cansat during launch. Due to size restrictions the computer was divided into two parts:

Link to competition page: [CanSat competition](https://www.cansatcompetition.com/index.html)

PART 1 - Consists of microcontroller, actuators, and pins for power supply for the whole flight computer.

PART 2 - Consists of sensors operating through I2C and UART, some actuators which could fit in part 1 has also been added .

My objective while designing this PCB was to keep microcontrollers, actuators and main power supply in same board as all actuators indivisually require an independent signal from the micro-controller, while I2C is a common signal for I2C operable devices, this reduced the wires used to connect two parts.

All the sensors used in the computer were pre-fabricated, hence I did not consider the impedance while designing and working with the default parameters. I had started working on this PCB by the end of 1-1 and wasn't aware with the importance of trace width and kept an arbitrary value of 0.5 mm for all connections.

NOTE: Board is rectangle of size 76 x 74 mm

Both the PCBs are a 2 - Layered PCB, designed on the free version of EAGLE software.

PART-1:

![Schematic_Part1_2023](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part1/Schematic_Part1.png)

![Layout_1st Layer(Top)](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part1/Layout_1st%20Layer(Top).png)

![Layout_16th Layer (Bottom)](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part1/Layout_16th%20Layer%20(Bottom).png)

Design Files:
[Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part1/2PCB-Part1.sch)
[Layout](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part1/2PCB-Part1.brd)

Part-2:

![Schematic_Part2_2023](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part2/Schematic_Part2.png)

![Layout_1st Layer(TOP)_Part2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part2/Layout_Layer1%20(Top).png)

![Layout_Layer16 (Bottom)_Part2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part2/Layout_Layer16%20(Bottom).png)

Design Files:
[Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part2/2PCB-Part2.sch)
[Layout](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2023/2PCB-Part2/2PCB-Part2.brd)