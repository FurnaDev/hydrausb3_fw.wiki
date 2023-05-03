# How to build flash and use examples on Windows with MSY2/MINGW64 shell
## Build the firmware source code for HydraUSB3(CH569W MCU) with MSY2/MINGW64 shell
### How to build the firmware source code for HydraUSB3(CH569 MCU) with MSY2/MINGW64 shell

### Prerequisites
* Download open source GCC RISC-V v12.2.0 from https://github.com/hydrausb3/riscv-none-elf-gcc-xpack/releases
  * Extract the archive
* Download [MounRiver_Studio_Community_Win_V130.zip](http://file.mounriver.com/upgrade/MounRiver_Studio_Community_Win_V130.zip)
  * MounRiver_Studio_Community_Win_V130.zip sha256 shall be equal to **2d0f24426841ab01d7912c0a732c74c1aca24bf77c6ad580f3ae6d6b513c53bb**
  * Extract and Install it
* Install [MSYS2/MINGW64](https://www.msys2.org/)
  * Follow all the steps including "Now MSYS2 is ready for you. You will probably want to install some tools and the mingw-w64 GCC to start compiling:" 
    * `pacman -S --needed base-devel mingw-w64-x86_64-toolchain git`

### Clone the hydrausb3_fw repository with git
* Start `mingw64`
```
cd ~
git clone --recursive https://github.com/hydrausb3/hydrausb3_fw.git
```

#### Windows 10 x64 + open source GCC RISC-V v12.2.0 with [MSYS2/MINGW64](https://www.msys2.org/)
* Start mingw64
* Add the path to "GCC RISC-V v12.2.0" (example with nomultilib version 
`xpack-riscv-none-elf-gcc-12.2.0-1-win32-x64.zip` extracted in `c:` and renamed `xpack-riscv-none-elf-gcc-12.2.0-1-win32-x64_wch_nomultilib`) bin directory
  * `PATH="/c/xpack-riscv-none-elf-gcc-12.2.0-1-win32-x64_wch_nomultilib/bin/":$PATH`
* Change current directory to firmware example (here HydraUSB3_Blink_ULED)
  * `cd ~/hydrausb3_fw/HydraUSB3_Blink_ULED`
* Clean and build the firmware example
  * `make clean all`
* The flashable firmware with `wch-ch56x-isp` (*.bin) is available in `~/hydrausb3_fw/HydraUSB3_Blink_ULED/build/HydraUSB3_Blink_ULED.bin`

#### Windows 10 x64 + MounRiver Studio Community Win V130 with [MSYS2/MINGW64](https://www.msys2.org/)
* Start mingw64
* Add the path to "RISC-V Embedded GCC" bin directory
  * For **MounRiver Studio Community Win V130(or more)**
    * `PATH="/c/MounRiver/MRS_Community/toolchain/RISC-V Embedded GCC/bin/":$PATH`
* Change current directory to firmware example (here HydraUSB3_Blink_ULED)
  * `cd ~/hydrausb3_fw/HydraUSB3_Blink_ULED`
* Clean and build the firmware example
  * `make clean all`
* The flashable firmware with `wch-ch56x-isp` (*.bin) is available in `~/hydrausb3_fw/HydraUSB3_Blink_ULED/build/HydraUSB3_Blink_ULED.bin`

## Flash and use hydrausb3_fw example(s)

### Prerequisites
* Start `mingw64`
* Install pkg-config and libusb-1.0-0-dev
  * `pacman -S mingw-w64-x86_64-pkgconf mingw-w64-x86_64-libusb`

### Clone & build wch-ch56x-isp
* Start `mingw64`
```
cd ~
git clone --recursive https://github.com/hydrausb3/wch-ch56x-isp.git
cd wch-ch56x-isp
make clean all
```
### Flash and use hydrausb3_fw example
1. On HydraUSB3 (disconnect any cable/power supply) and add a Jumper on `Flash Mode P3`
1. Connect “USB A Male to USB A male cable” to HydraUSB3 then the other side to PC (USB2 or USB3 port)
1. The PC shall detect an "Unknown Device" enumerated with USB2 HS (for 10s econds only)
   * Download & Execute [Zadig](https://github.com/pbatard/libwdi/releases/latest) (don't worry if meanwhile the "Unknown Device" disappears and a new HYDRA USB3.0 appears)
     * In Zadig create a new device (Device → Create New Device) "WinChipHead bootloader (WinUSB device)" for the `USB PID 4348 VID 55E0` using WinUSB driver
	   * This will install a device that uses WinUSB driver and a folder named "usb_driver" in your home direcotry containing the files used during the installation of the device (you *cannot* re-use this on other computers)
       * Note when the board is first powered-on or reset while a Jumper is on `Flash Mode P3`, after 10s of inactivity the bootloader exits and run the program; anyway if you run commands in bootloader mode (i.e. you flash a firmware)the board will remain in bootloader mode until you explicetely reset it
         * You can just reset the board to re-enter in bootloader by pressing(1s) & releasing `3V3 DISABLE` button at left of USB3 connector while a Jumper is on `Flash Mode P3`
         * During the 10 seconds where the bootloader is active, you can check it is well recognized with windows `PowerShell` with command ```Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -match '^USB\\VID_4348' } | Format-List``` which shall find
```
		HardwareID                  : {USB\VID_4348&PID_55E0&REV_2700, USB\VID_4348&PID_55E0}
		Manufacturer                : WinChipHead
		PNPClass                    : USBDevice
		Present                     : True
		Service                     : WinUSB
```
4. To avoid the 10s timeout, quickly launch `wch-ch56x-isp` to flash and verify the hydrausb3_fw example (here `HydraUSB3_Blink_ULED`)
   * `./wch-ch56x-isp -v flash ~/hydrausb3_fw/HydraUSB3_Blink_ULED/obj/HydraUSB3_Blink_ULED.bin`
1. On HydraUSB3 Remove the Jumper on `Flash Mode P3`
1. On HydraUSB3 Press(1s) & Release the `3V3 DISABLE` button (at left of USB3 connector) to reset the board
  * The HydraUSB3 board shall execute the HydraUSB3_Blink_ULED firmware example by blinking the ULED
  * Note: If you press UBTN the ULED blink very fast