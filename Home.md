# eCScope
## Hardware Documentation
***
**PCB Name:** Measure I,U & INA260 board (eCScope board)

**PCB version:** 1.0.0

**Document version:** 1.0.0

**Made by:** eComet

**Date:** 2.10.2022

_**Introduction:**_
PCB is used to measure current or voltage simultaniously at two IC’s INA260. Both IC’s can be measured 
simultaneously. Four parameters can be measured in one moment. The board is used as a measure collector or a stack 
for data that are trasfered to Raspberry PI computer by I2C network. Throughput of I2C nework ensures the speed of 
measurement. The value of simultaneous measurment (1-4) determines the amount of measured points in a time 
frame.
Board is compatible with Raspberry Pi 4+.

![pic01: Main board](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic01.png)

_**Connection with Raspberry Pi:**_
Board can be connected with Raspberry PI three possible ways of I2C network.
• Quiic I2C 4pin cable (max 30 cm length) 
• Seed Grove I2C 4pin cable (alternatively to Ouiic) (max 30 cm length)

![pic02:I2C connectors Qwiic, Seed Grove](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic02.png)
> I2C connectors Qwiic, Seed Grove

• eComet I2C 5pin cable (proprietary AMP - TE CONNECTIVITY, 5-103673-4, 104257-4) (max 2m length)

![pic03:I2C eComet connector](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic03.png)
> I2C eComet connector

_**Measure connection:**_
Measure ports are located at the bottom side of the PCB board.

![pic04:Measure current & voltage connectors](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic04.png)
![pic05:Measure current & voltage connectors](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic05.png)
> Measure current & voltage connectors

![pic06:Measure current & voltage connectors](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic06.png)
> Current & Voltage Ports
 


