Before starting a build, first determine for what target you want to build:
 - Raspberry PI
 - QEMU emulator (if you have no hardware, or don't want to test on hardware)

## Raspberry PI
For raspberry pi you have to decide which version of PI you have (e.g. PI zero, PI 3 or PI 4).
> The Playground was tested against a PI4, so if you choose a different hardware platform you might run into issues. contact me if you do.

For [PI4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) the default setup is OK. you can proceed to Start building.
For Any other PI (e.g. PI one) ; change the local.conf file: [local.conf](https://github.com/altenstef/build-playground/blob/master/local.conf) and change: 
`
MACHINE="raspberrypi4"
`
to 
`
MACHINE="raspberrypi"
`
Possibilities:
`
#This sets raspberry pi machine; also set IMAGE_FSTYPES to include rpi-sdimg additional
MACHINE = "raspberrypi4"
#MACHINE = "raspberrypi"
#MACHINE = "raspberrypi0"
#MACHINE = "raspberrypi0-wifi"
#MACHINE = "raspberrypi2"
#MACHINE = "raspberrypi3"
#MACHINE = "raspberrypi4"
#MACHINE = "raspberrypi-cm"
#MACHINE = "raspberrypi-cm3"
`
## QEMU Emulator