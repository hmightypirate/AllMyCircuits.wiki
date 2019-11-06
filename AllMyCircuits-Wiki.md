## Welcome to the AllMyCircuits wiki!

This Wiki contains information about the AllmyCircuits Repository code. Basically, Allmycircuits contains code for a line follower robot based on the ARM microcontroller STM32F103 (the one used in the Blue pill Board).

All the code examples use the C-based libopencm3 library [https://libopencm3.org](https://libopencm3.org)

The repository also holds the code for:
* Bluepill's hardware C drivers with examples.
* A lap stopwatch (called lapcounter) so we can count the time to complete a lap.

The code of the latest version for the Line follower robot can be found in [Line Follower](https://github.com/hmightypirate/AllMyCircuits/tree/develop/src/mightybug_a)

## Installation and Compilation

If you want to compile and use the code for the line follower, better read the README at the repo as it provides the most to-date information of installation, compilation and configuration issues.

For generic instructions about uploading binaries to the STM32F103 (with the blue/black pill) or similar follow the  instructions of the Readme file at the root of the project [https://github.com/hmightypirate/AllMyCircuits](https://github.com/hmightypirate/AllMyCircuits)

For the hardware part and concrete car implementations read this wiki.

## Line Follower car instances
Each line follower robot instance is a combination of code, board and chassis. All the boards and code are retro-compatible, because the follow the same schematic. 

You will find specific information of each car in its individual pages. Ordered chronologically those are:

* [Drakkar](https://github.com/hmightypirate/AllMyCircuits/wiki/Drakkar-(Line-Follower-Car))
* [Tanngnjóstr](https://github.com/hmightypirate/AllMyCircuits/wiki/Tanngnjóstr-(Line-Follower-Car))
* [Tanngrisnir](https://github.com/hmightypirate/AllMyCircuits/wiki/Tanngrisnir-(Line-Follower-Car))
* [Buri Buri](https://github.com/hmightypirate/AllMyCircuits/wiki/Buri-Buri-(Micromouse))


## Tips and tricks

This is a list of different methods we have employed to build certain functionality of the car (e.g. telemmetry, circuit mapping, etc.).

* Circuit TODO
* Telemmetry TODO
* Circuit Mapping: TODO

TODO
