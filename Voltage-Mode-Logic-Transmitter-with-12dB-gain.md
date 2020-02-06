This work is part of a master course lecture (Mixed-Signal Design) in collaboration with Prof. Khaldoun Abu Gharbieh.

![Cell](https://raw.githubusercontent.com/moe-abukhalifa/projects/master/VMLT%20Cell.PNG)

10Gb/s Voltage mode logic transmitter using **CMOS 28nm technology** and design the transmitter to operate at all process variations coroners (FF, SS , FS, SF), different temperature (-40 27 125) and different supply voltage (0.9V 1.0V 1.1V), moreover, to achieve 12 dB gain.

The main idea behind this work is to obtain a feed-forward relationship between the current output state and the next value to transmit. The 12dB gain will be added to the signal once the transimtion is of date is **01** or **10**, in case the new value is similar to the previous data, the transmitter must reduce the gain to ensure a smoother transition for the following bit and reduce rise/fall time of the signal. 

The figure below demonstrates the basic idea of the transmitter data transmitted is "**01100101011001010**":
![signal](https://github.com/moe-abukhalifa/projects/blob/master/diff%20swing%20VMLT.PNG)

* The data is provided parallelly then goes through a 10bit-serializer designed in the same project. 
* For more details on the schematic level and transistors sizing of the transmitter [10GB-VMLT.pdf](https://github.com/moe-abukhalifa/projects/blob/master/Voltage-Mode%20Logic%20Transmitter%20with%2012dB%20gain%20.pdf)





 
