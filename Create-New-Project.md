
* [Install PlatformIO](https://platformio.org/platformio-ide)
* Run VSCode
* [Install platform-simcom](https://github.com/umeshwalkar/platform-simcom/wiki/PLATFORM-SIMCOM#simcom-development-platform-for-platformio)
* PlatformIO Home Page [+ New Project]

## Tool Chain
* download toolchain from [here](https://github.com/umeshwalkar/LIB/raw/master/simcom/toolchain-armcc-rcvt-v3.1-build-569.zip).
* unzip it. There is one "readme.txt" file for further guidlines.

## Project Wizard
* enter Name
* enter Board: simcom868 
* enter Framework: embeddedat
* [Finish] 

From created project open **platformio.ini** and edit keyword values:
```ini
[env:simcom868] ; don`t touch
platform = simcom ; don`t touch
framework = embeddedat ; don`t touch
board = simcom868 ;  (others comming soon)
```
**Project src folder:** Add files ... whatever.c in "src->applicaion" only

**PlatformIO Tasks**

Rebuilt IntelliSense Index (once)

**Build**
* open "powershell" terminal and run "./SIM868M32.bat"

**Clean**
* open "powershell" terminal and run "./SIM868M32.bat clean"

**Upload**
* uploading through platformio is not supported yet.
* download flahser tool from [here](https://github.com/umeshwalkar/LIB/raw/master/simcom/SIM800_Series_download_Tools_Customer_v1.19.zip)
* browse **SIM868M32_EAT.cfg** file from project folder->core->SIM868M32_EMBEDDEDAT(or likewise) and flash it.

Enjoy...

>Note: Primary objectives of this project is to add multiple simcom modules and integrate with paltformio for easy build.
With the python script we can have better integration for build, clean and upload processes like [Georgi Angelov](https://github.com/Wiz-IO) has done.
but I am not good in python or makefile scripting.
If any one want to take that opportunity I would like to highlight his work on this repository. 

