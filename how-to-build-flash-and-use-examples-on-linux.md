# How to build flash and use examples on Linux with shell

## Build the firmware source code for HydraUSB3(CH569W MCU)
Toolchain available and compatible:
* Open source GCC RISC-V v12.2.0 toolchain https://github.com/hydrausb3/riscv-none-elf-gcc-xpack/releases
* MRS_Toolchain_Linux_x64_V1.50 (Toolchain&Debugger)
* MounRiver_Studio_Community_Linux_x64_V120 (RISC-V IDE Community) from shell
### Prerequisites
* Tested on Ubuntu x64 22.04 LTS & 20.04 LTS(does not work on ArchLinux)
* Download open source GCC RISC-V v12.2.0 from https://github.com/hydrausb3/riscv-none-elf-gcc-xpack/releases
  * Extract the archive and add the bin directory to your PATH
  * `PATH=$PATH:~/xpack-riscv-none-elf-gcc-12.2.0-1/bin`
* Alternative closed source toolchain Download [MRS_Toolchain_Linux_x64_V1.50.tar.xz](http://file.mounriver.com/tools/MRS_Toolchain_Linux_x64_V1.50.tar.xz)
  * Extract the archive and install it like described in the README
  * Alternatively you can download [MounRiver_Studio_Community_Linux_x64_V120.tar.xz](http://file.mounriver.com/upgrade/MounRiver_Studio_Community_Linux_x64_V120.tar.xz)
    * Extract the archive and install it like described in the README
* Start a Terminal emulator
* Add the path to "RISC-V Embedded GCC" bin directory for **MRS_Toolchain_Linux_x64_V1.50**
  * `PATH=$PATH:~/MRS_Toolchain_Linux_x64_V1.50/RISC-V\ Embedded\ GCC/bin`
  * Alternatively add the path to "RISC-V Embedded GCC" bin directory for **MounRiver_Studio_Community_Linux_x64_V120**
    * `PATH=$PATH:~/MounRiver_Studio_Community_Linux_x64_V120/MRS_Community/toolchain/RISC-V\ Embedded\ GCC/bin`
* Prerequisites
  * Install git
    * `sudo apt install git`

#### Clone the hydrausb3_fw repository with git
```
cd ~
git clone --recursive https://github.com/hydrausb3/hydrausb3_fw.git
```
* Change current directory to firmware example (here HydraUSB3_Blink_ULED)
  * `cd ~/hydrausb3_fw/HydraUSB3_Blink_ULED`
* Clean and build the firmware example
  * `make clean all`
* The flashable firmware with `wch-ch56x-isp` (*.bin) is available in `~/hydrausb3_fw/HydraUSB3_Blink_ULED/build/HydraUSB3_Blink_ULED.bin`

## Flash and use hydrausb3_fw example(s)

### Prerequisites
* Install pkg-config and libusb-1.0-0-dev
  * `sudo apt-get install pkg-config libusb-1.0-0-dev`

### Clone wch-ch56x-isp repository with git
```
cd ~
git clone --recursive https://github.com/hydrausb3/wch-ch56x-isp.git
```
### Build wch-ch56x-isp code
```
cd ~
cd wch-ch56x-isp
make
```
### Flash and use hydrausb3_fw example
1. On HydraUSB3 (disconnect any cable/power supply) and add a Jumper on `Flash Mode P3`
1. Connect “USB A Male to USB A male cable” to HydraUSB3 then the other side to PC(USB2 or USB3 port)
1. The PC shall detect the WCH CH569W Bootloader (enumeration with USB2 HS)
   * You can check it is well recognized with `lsusb` which shall find `ID 4348:55e0 WinChipHead`
   * Note after 10s of inactivity the bootloader exit and run the program
     * You can just reset the board to re-enter in bootloader by pressing(1s) & releasing `3V3 DISABLE` button(at left of USB3 connector)
1. Launch(quickly to avoid 10s timeout) `wch-ch56x-isp` to flash(and verify) the hydrausb3_fw example (here `HydraUSB3_Blink_ULED`)
   * `sudo ./wch-ch56x-isp -v flash ~/hydrausb3_fw/HydraUSB3_Blink_ULED/obj/HydraUSB3_Blink_ULED.bin`
1. On HydraUSB3 Remove the Jumper on `Flash Mode P3`
1. On HydraUSB3 Press(1s) & Release the `3V3 DISABLE` button(at left of USB3 connector) to reset the board
* The HydraUSB3 board shall execute the HydraUSB3_Blink_ULED firmware example by blinking the ULED
  * Note: If you press UBTN the ULED blink very fast

