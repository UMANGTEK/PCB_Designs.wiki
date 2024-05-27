These are the PCB designs for CanSat 2024, a total of 5 revisions were made in design. 2nd Revision was given for printing, learning from which, improvements were made and finally 5th revision was given for final print.

Link to competition page: [CanSat competition](https://www.cansatcompetition.com/index.html)

Design 1- This was a drastic improvement from the computer I made for 2023. This was designed in such a way that we only needed to connect battries and the main switch, battery charging, and power distribution components like buck convertors were integrated in the design itself. Unlike last year, where we had to remove the battery for charging and buck convertors were placed externally, this had it all on board. The battery which we were using are 2x NCR18650B cells connected in series. This time noise reducing capacitors were also added.

Design 2- The overall idea remained the same as design - 1 some improvements were made in connectors which made it more user-friendly, and overvoltage protection for the microcontroller was also added without which the controller kept on getting burned due to voltage rising above 3.3V as the pins were 3.3v tolerant. <br /> PS. The GPS sensor was changed to Adafruit Ultimate Breakout 

This time I took care of trace width as per the current requirement for various components on board the flight computer which can be seen on design files.

NOTE: Board is a circle of diameter 126 mm with 20 mm diameter hole in center
<br />
<br />
<br />
<br />
*Design - 1 (2nd Revision of design, which was printed):*

This is the overall schematic, this time the space provided was big enough to fit all components on a single board. <br />
(More localized view given below for better view)
![Overall Schematic_D1](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Schematic_Overall.png)

![Power_Design1_Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Schematic_Power.png)

![Actuators_Design1_Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Schematic_Actuators.png)

![Sensors_Design1_Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Schematic_Sensors.png)

![Microcontroller_Design2_Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Schematic_Microcontroller.png)

![Layout_TOP_D1](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Layout_TOP%20Layer.png)

![Layout_BOTTOM_D1](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/Layout_BOTTOM%20Layer.png)


Design Files: 
[Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/PCB-2.0_v16.sch)
[Layout](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_1/PCB-2.0%20v40.brd)
<br />
<br />
<br />
<br />
*Design - 2 (5th Revision of design, which was printed):*

![Overall Schematic D2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Overall%20Schematic.png)

![Power Subsection D2 Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Scheamtic_Power_Subsection.png)

![Actuators subsectin D2 Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Schematic_Actuators_Subsection.png)

![Microcontroller Subsection Schematic D2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Schematic_Micro-Controller.png)

![Sensor Subsection Schematic D2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Schematic_Sensors_Subsection.png)

![Layout TOP lYer D2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Layout_Top%20Layer.png)

![Layout Bottom layer D2](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/Layout_Bottom%20Layer.png)

A lot of the libraries for the design were made by me, for example the libraries for MINI-360 buck convertor, XT30 & MT60 connectors aren't available on the internet easily at the time of this project, hence were made by me.

Design Files: 
[Schematic](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/PCB%205.0%20_%202024%20v29.sch)
[Layout](https://github.com/UMANGTEK/PCB_Designs/blob/main/CanSat2024/Design_2/PCB_5.0___2024_v51.brd)