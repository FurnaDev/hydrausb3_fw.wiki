# How to build flash and use examples on Linux with MounRiver Studio "RISC-V IDE (Community)"

## Build the firmware source code for HydraUSB3(CH569W MCU) with MounRiver_Studio_Community_Linux_x64
### Prerequisites
* It is recommended to use MounRiver Studio "RISC-V IDE (Community)" to build the source code 
  * See http://www.mounriver.com/download
* Tested on Ubuntu x64 22.04 LTS & 20.04 LTS(does not work on ArchLinux) + [MounRiver_Studio_Community_Linux_x64_V130.tar.xz](http://file.mounriver.com/upgrade/MounRiver_Studio_Community_Linux_x64_V130.tar.xz)
  * MounRiver_Studio_Community_Linux_x64_V130.tar.xz sha256 shall be equal to **dd692f617b1c67a66d27a85d3e19e65668e8f462df7a732d6cd40803d663c762**
  * Extract the archive and install it like described in the README
* Install git
  * `sudo apt-get install git`

#### Clone the hydrausb3_fw repository with git
```
cd ~
git clone --recursive https://github.com/hydrausb3/hydrausb3_fw.git
```

#### Import and build the examples projects in MounRiver Studio (it is based on Eclipse IDE)
* Launch MounRiver Studio Community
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
    * Left Click on any project(s) (or choose multiple projects too) to highlight them
    * Right click on the highlighted project(s) and choose `Build Project` or `Build Projects`
    * If all is ok the project(s) shall build fine and display in `Console` "Build Finished. 0 errors, 0 warnings."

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
make clean all
```
### Flash and use hydrausb3_fw example
1. On HydraUSB3 (disconnect any cable/power supply) and add a Jumper on `Flash Mode P3`
1. Connect “USB A Male to USB A male cable” to HydraUSB3 then the other side to PC(USB2 or USB3 port)
1. The PC shall detect the WCH CH569W Bootloader (enumeration with USB2 HS)
   * You can check it is well recognized with `lsusb` which shall find "ID 4348:55e0 WinChipHead"
   * Note after 10s of inactivity the bootloader exit and run the program
     * You can just reset the board to re-enter in bootloader by pressing(1s) & releasing `3V3 DISABLE` button(at left of USB3 connector)
1. Launch(quickly to avoid 10s timeout) `wch-ch56x-isp` to flash(and verify) the hydrausb3_fw example (here `HydraUSB3_Blink_ULED`)
   * `sudo ./wch-ch56x-isp -v flash ~/hydrausb3_fw/HydraUSB3_Blink_ULED/obj/HydraUSB3_Blink_ULED.bin`
1. On HydraUSB3 Remove the Jumper on `Flash Mode P3`
1. On HydraUSB3 Press(1s) & Release the `3V3 DISABLE` button(at left of USB3 connector) to reset the board
* The HydraUSB3 board shall execute the HydraUSB3_Blink_ULED firmware example by blinking the ULED
  * Note: If you press UBTN the ULED blink very fast

