# Problem Definition
 
### Design a castle building robot which ensures safe operations with user interaction, should be rugged and sustain heavy loads. The dimensions of the robot should be nearly 30x30x30 cubic cm and its weight should not exceed 4 kg. It should build the castle neatly with given resources. The height of the castle should be 15 inches. The dimensions of the block should be 5x5x5 cubic cm.The cost of the robot should not exceed INR 3500. It should be able to pick up geometrical objects and place accordingly to build the castle neatly. It should follow the commands transmitted through wireless remote and should also be able to detect the shape and size of the object and move freely

## List of inputs and outputs of the system
Contents|Input|Output
-|-|-
Energy|Electrical Energy|Mechanical Energy
Material|Building Blocks|Castle
Data|Building Commands|Beep On Completion of task

## Black Box Representation

![](https://user-images.githubusercontent.com/47109483/52931149-57456f00-3371-11e9-96f4-22f7b1a14d54.JPG)

# 

## List of Main Functions of the System
### 1.	The robot should sense and detect the block.
### 2.	It should pick the block precisely.
### 3.	It should place the block accurately to construct the castle neatly.

# 
## User Interaction System Behavior Table



OPERATIONS|USER INTERACTIONS|SYSTEM  BEHAVIOR
-|-|-
|1.switch on/off|Press the switch on or power it on|* It computes the full conection of the circuit|
|               |                                  |* Energy starts flowing|
|               |                                  |* starts working if connections are correct|
|               |Press the switch off or power it off|*it disconnects the circuit|
|               |                                    |*energy stops flowing|
|               |                                   |*model does not work|
|2.movements    |Need to instruct the device to move|*read the instruction|
|               |                                   |*move in specific direction|
|3.Holding and placing	|Instructing the device	|* sense the block  pick  up the blocks|
|               |                               |*place it on the desired location|
|4.operations   |Instructing the device         |*it needs to rotate 360degree|
|               |                               |*needs to sense the block which is kept in front of it|

#                         Functional Tree

![](https://user-images.githubusercontent.com/47109483/52931804-bc9a5f80-3373-11e9-9385-c48cb312c263.JPG)

#                        Glass Box

![](https://user-images.githubusercontent.com/47109483/52931854-f703fc80-3373-11e9-8cd5-3b0b1e1f24f5.JPG)

# Morphological Chart

|Function|Mean 1|Mean 2	|Mean 3	|Mean 4|
|-|-|-|-|-|
|1.Robot Control|Mobile|Computer|Remote Controller|Joystic Controller|
|2.Signal Control|Bluetooth|Wireless(WIFI driver)|Ethernet Cables|Gesture control|
|3.Bot Movement|Wheels & motors|Belts|Belt & pulley|Chain & wheels|
|4.Arm movement|Dc Motor|Servo motor|Stepper motor|Gear & servo motor|
|5.Holding Block|Claw|Hook|Magnet|End fixed Claw(i.e. one end fixed and other with movement)|

### DEsign 1
![](https://user-images.githubusercontent.com/47109483/52932551-19971500-3376-11e9-9475-da56180d9007.jpg)

### Design 2
![](https://user-images.githubusercontent.com/47109483/52932552-19971500-3376-11e9-9d26-ea2487e0a04d.jpg)

### Design 3
![](https://user-images.githubusercontent.com/47109483/52932553-19971500-3376-11e9-922e-712471c6b361.jpg)

### Design 4

![](https://user-images.githubusercontent.com/47109483/52932555-1a2fab80-3376-11e9-9d04-4a30035df88d.jpg)