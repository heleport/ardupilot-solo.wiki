## Install GCC Arm embedded
* `brew install gcc-arm-none-eabi-47`

### Manually
* `wget https://launchpad.net/gcc-arm-embedded/+milestone/4.7-2014-q2-update`
* `tar xjf gcc-arm-none-eabi-4_7-2014q2-20140408-mac.tar.bz2`
* `./gcc-arm-none-eabi-4_7-2014q2/bin/arm-none-eabi-gcc --version`
* `sudo ln -s /Users/alex/dev/gcc-arm-none-eabi-4_7-2014q2/bin/arm-none-eabi-gcc /usr/local/bin/arm-none-eabi-gcc`
* `arm-none-eabi-gcc --version`

```
(ddc) Alexs-MacBook-Air:bin alex$ ./arm-none-eabi-gcc --version
arm-none-eabi-gcc (GNU Tools for ARM Embedded Processors) 4.7.4 20140401 (release) [ARM/embedded-4_7-branch revision 209195]
Copyright (C) 2012 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

## How to build

1. Clone the repo
1. Clone https://github.com/3drobotics/PX4NuttX beside it
1. Clone https://github.com/3drobotics/PX4Firmware-solo, rename its folder to `PX4Firmware`
1. Now you should have three folders beside each other: `PX4NuttX`, `PX4Firmware` and `ardupilot-solo`
1. `cd ardupilot-solo/ArduCopter`
1. `make px4-clean`
1. `make px4-v2`
1. `make sitl` to make `ArduCopter.elf`
