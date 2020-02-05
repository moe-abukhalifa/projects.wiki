# Welcome to the [iADC](https://github.com/moe-abukhalifa/iADC/blob/master/iADC.PNG) wiki!

This 10bit-[iADC](https://github.com/moe-abukhalifa/iADC/blob/master/iADC.PNG) project is a part of the master degree I obtained in July/2019, on a span of three semesters.  

![iADC](https://raw.githubusercontent.com/moe-abukhalifa/iADC/master/iADC.PNG)

### Introduction to the project

The Integrated System & Circuit Design 'ISCD' Master course's project has a duration of 3 semesters 
covers all aspects of the analogue circuit design, full-custom layout, digital circuit design and 
implementation and lab evaluation of an integrated circuit.

It not only provides practical experience, but also soft skills like project planning, teamwork,
technical documentation and presentation skills.

The topic of the ISCD project is a dual-slope integrating Analog-to-Digital converter. The semesters 
session "Introduction to the Project" mainly covers the concept work and analogue circuit design of
all necessary circuit blocks for the integrating ADC (IADC).


### The team onboard: 
Moh'd Abu Khalifa & Ram Ratnaker Reddy Bodha was the group I worked with during the span 
of the project.

Test chip specification, project tasks and general setup can be found [here](https://github.com/moe-abukhalifa/iADC/blob/0c20fe30bb35f377bac19508d0e8edbe1d0bdfc1/Proj_IADC_intro.pdf)

## Semester I
### Verification Plan
Once the concept is realised the next was to prepare a [verification plan](https://github.com/moe-abukhalifa/iADC/blob/master/Iadc_verification.pdf) on how to verify the developed circuitries based on the previous specification and requirements.
The plan is based on a timing diagram of the control signals and finite-state machine (FSM) 
 
### Analog Front End
In conjunction with Analog-design and Circuit-design lectures, we divided the project tasks of the analogue part of the [iADC](https://github.com/moe-abukhalifa/iADC/blob/master/iADC.PNG) into two main parts as follows:
1. Mr Ratnakar tasks:
* Integrator
* Switches
* Current reference circuitry  
2. My own tasks:
* [comparator](https://drive.google.com/file/d/16v4_eBu8lbGhiPOVA55x_IL39iwy_2eS/view?usp=sharing)
* Test interface

To apply the verification plan, a test bench was developed using **Cadence EDA tool/Virtuoso** alongside with the schematic of each individual circuit (Integrator, comparator, switches and current source). 

The test bench was structured to first reset the [iADC](https://github.com/moe-abukhalifa/iADC/blob/master/iADC.PNG) then apply several reasonable inputs within the specified range and other extreme cases such as MAX input, Zero input, above max input to observe the behaviour and verify that the design achieves the target goal of 
* 10-bit accuracy
* 40 Mhz frequency 
* INL and DNL

Once the circuit achieves the target, we decided to run **Monte-Carlo simulations** to ensure the stability of the design against the process, supply, and temperature variations.

Comparator
* Mean Offset 250 uV
* Sigma value 633 uV

Integrator
* Gain 188.9 V/V
* Offset 553.8 uV
* Vcm variations 99.06 mV
## Semester II
While the second course of a lecture on Analog design taught us very important techniques to reduce noise and offset cancellation on the ADC, there was little time to adapt and change the design, therefore, we started designing the digital control unit in order to meet the deadlines and stay on the time plan. 

### Digital Front End 
Based on the concept developed last semester, we were able to create an accurate timing diagram as seen below. 
![Timing Diagram](https://raw.githubusercontent.com/moe-abukhalifa/iADC/master/iadc2.PNG)

* Phase Cap Reset -->     10 Clk Cycle
* Phase S1 S3 Overlap --> 3 Clk Cycle
* Phase Integration  -->  1024 Clk Cycle
* Phase S1 S2 NOV   -->   3 Clk Cycle
* Phase De-Integ   -->    t1 Clk Cycle
* Stop De-Integ     -->   1024-t1 Clk Cycle
* Buffering        -->    8 Clk Cycle

To realize this in VHDL (see code) 4-bit state machine with 9 states is needed. The figure below demonstrates the FSM of the control unit.

![FSM](https://raw.githubusercontent.com/moe-abukhalifa/iADC/master/FSM.PNG)
### Cap Reset Phase:
* In this phase, the switch S3 is closed and all other switches are opened until the capacitor is discharged. To calculate the phase time, from the equation below 8*RC seconds are required to discharge the capacitor voltage to less than 0.5 LSB.
*  `Vout = Vcap * exp (-τ/RC)`
* Worst case switch resistance RS3 = 750Ω.
* Capacitor value, C = 10.7p F.
* RC = 8.025 ns. Discharge time equals to 8*RC = 64ns.

**More details about the FSM phases design and structure can be found [here](https://github.com/moe-abukhalifa/iADC/blob/master/Abu_Khalifa_IADC_Presntation(1).pdf).**

### Layout Design
* Analog Layout

Once the analogue front end and digital front end are completed and verified. 
It's time to create the layout design using 350 uM CMOS technology. As seen below in the layout figure, the circuit is designed with consideration to match signal routes, isolate noisy signals away from sensitive nets, and follow the main signal trace; the input is on the right side and output on the left side. 

![Analog Layout](https://raw.githubusercontent.com/moe-abukhalifa/iADC/master/layout.PNG) 

* Control Unit Place & Route 


