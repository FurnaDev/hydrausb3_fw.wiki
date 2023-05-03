# How to build flash and use examples on Windows with MounRiver Studio IDE
## Build the firmware source code for HydraUSB3(CH569W MCU) with MounRiver Studio IDE
### How to build the firmware source code for HydraUSB3(CH569 MCU) with MounRiver Studio(Eclipse based) IDE
It is recommended to use MounRiver Studio "Embedded RISC-V IDE" or "RISC-V IDE (Community)" to build the source code 
* See http://www.mounriver.com/download
* Windows 10 x64 + MounRiver Studio Community Win V130 tested with success
  * MounRiver_Studio_Community_Win_V130.zip sha256 shall be equal to **2d0f24426841ab01d7912c0a732c74c1aca24bf77c6ad580f3ae6d6b513c53bb**

### Prerequisites
* Install [MSYS2/MINGW64](https://www.msys2.org/)
  * Follow all the steps including "Now MSYS2 is ready for you. You will probably want to install some tools and the mingw-w64 GCC to start compiling:" 
    * `pacman -S --needed base-devel mingw-w64-x86_64-toolchain git`

### Clone the hydrausb3_fw repository with git
* Start `mingw64`
```
cd ~
git clone --recursive https://github.com/hydrausb3/hydrausb3_fw.git
```
Note: 
By default mingw64 directory with home/user is in C:\msys64 (if you have respected the installation using default directory for msys2)
* To know the path from mingw64 shell to full windows path just do a right click on "mingw64 shortcut"(on your desktop) an do "Open file location" that path will corresponds to the root directory in mingw64 shell (corresponding to msys2 directory in fact which include your home, mingw64 ...)

### Import examples project(s) in MounRiver Studio (it is based on Eclipse IDE)
* Launch MounRiver Studio
  * Select a directory workspace (use the default one)
  * Select Menu `File` => `Import...`
    * In Import Windows choose `General` => `Existing Projects into Workspace`
      * Select `Next >`
      * A window `Import Projects` appears
        * Click on  `Browse` near "Select root directory:" and choose `hydrausb3_fw` directory
          * Click on `Select Folder`
        * Select the different project(s) you want to import (in `Projects`)
        * Click on `Finish`
  * Project Explorer now show all imported projects
    * Left Click on any project (or choose multiple projects too) to highlight them
    * Right click on the highlighted project and choose `Build Project` or `Build Projects`
    * If all is ok the project shall build fine and display in `Console` "Build Finished. 0 errors, 0 warnings."

## Flash and use hydrausb3_fw example(s) with wch-ch56x-isp with [MSYS2/MINGW64](https://www.msys2.org/)
### Prerequisites
* Install pkg-config and libusb-1.0-0-dev
  * `pacman -S mingw-w64-x86_64-pkgconf mingw-w64-x86_64-libusb`

### Clone & build wch-ch56x-isp
* Start `mingw64`
```
cd ~
git clone --recursive https://github.com/hydrausb3/wch-ch56x-isp.git
cd wch-ch56x-isp
make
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