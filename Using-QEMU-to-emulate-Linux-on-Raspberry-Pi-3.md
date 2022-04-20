QEMU is an emulator for emulating machines and the processor-specific instruction set architecture used on the machine.
As a software developer when faced with a lack of physical hardware, QEMU helps in emulating the hardware to continue development for the hardware.

One such commonly used board is the Raspberry Pi which has a Broadcom SoC with an ARM 64-bit core.

Here I will describe the steps to boot into a Linux environment on the Raspberry Pi 3 using QEMU.
The Machine used to run QEMU
```
Distributor ID:	Ubuntu
Description:	Ubuntu 20.04.3 LTS
Release:	20.04
Codename:	focal
```
## Getting QEMU ##
`sudo apt-get install qemu-system-arm`

## Building Raspberry Pi images ##
Even though the core Linux OS version may be the same on different embedded platforms, they differ in the kernel modules, drivers written specifically for the peripherals on that platform.

We will use Buildroot to manage the build process.
It is better to add buildroot as a submodule to your repo. This helps in syncing easily with the Buildroot project without reorganizing your repo contents.

Buildroot contains board configuration files for many boards.
Under the buildroot/configs directory 
![image](https://user-images.githubusercontent.com/13454264/164189542-d11e6b56-9e15-4a12-9b49-219acde199bd.png)

Run below commands from outside your buildroot directory which is added as a submodule to begin complete build for Raspberry Pi 3 64-bit
```
make -C buildroot defconfig BR2_DEFCONFIG=configs/raspberrypi3_64_defconfig
make -C buildroot
```