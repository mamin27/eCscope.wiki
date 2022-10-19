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
 
Measurement can be processed by two modes:
 
• Classic mode:
> measured cables are connected to KF2EDG 2P 3.5/3.81 Plug in terminal blocks and then pull into terminal sockets

![pic07:KF2EDG connector](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic07.png)
> KF2EDG connector
> measure current: Use port J4 and j5
> max current for measure is +-15A , circuit is protected with fuses FU1 and FU2.

![pic08:Current Fuses](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic08.png)

> Current Fuses

> Measured voltage drop resistor is inside of INA260 chip
> positive or negative values of measurement are intended for connection order from pin 1→2 or 2→1 at port J4 and J5
> measure voltage: Use port J2 and J3
> max voltage is +-24 V per port.
> Each port has two pins [measure pin, ground pin]
• Test Hook Clip Jumper mode:
> measure current: Use port SV1, pin 1-2 and 3-4 for connecting measure probes 
> recommended measure probes are Test Hooks

![pic09:Port SV1](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic09.png)
> Port SV1

![pic10:Test Hook Clip Jumper](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic10.png)
> Test Hook Clip Jumper

> measure voltage: Use port SV1, pin 5-6 (ground) and pin 7-8 as voltage measure points. Optional choice port J7 as ground port for banana cable and alligator clip

![pic11:banana cable & alligator clip](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic11.png)
> banana cable & alligator clip

_**Set I2C address:**_
• INA260 chip use address from range 0x40 ... 0x47

![pic12:I2C address list](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic12.png)
> I2C address list

![pic13:Address setting for INA260 Chip A & B](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic13.png)
> Address setting for INA260 Chip A & B

![pic14:Address jumper at PCB](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic14.png)
> Address jumper at PCB

_**Other information:**_
• At PCB is also I2C memory chip that’s used for profile storing and calibration of measurement

![pic15:Memory chip for storing profile and calibration data](https://github.com/mamin27/ecscope/blob/main/wiki/_hw/_1.0.0/pic15.png)
> Memory chip for storing profile and calibration data
> INA chip also has a red ALARM LED diode alarm on the left side of PCB. LED will turn on when measurement ALARM is reached.







