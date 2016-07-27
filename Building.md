
==Install GCC Arm embedded==
* https://launchpad.net/gcc-arm-embedded/+milestone/4.7-2014-q2-update

==How to build==

1. Clone the repo
2. Clone https://github.com/3drobotics/PX4NuttX beside it
3. Clone https://github.com/3drobotics/PX4Firmware-solo, rename its folder to `PX4Firmware`
4. Now you should have three folders beside each other: `PX4NuttX`, `PX4Firmware` and `ardupilot-solo`
5. `cd ardupilot-solo/ArduCopter`
6. `make px4-v2`
7. `make sitl` to make `ArduCopter.elf`
