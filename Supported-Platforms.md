Lynsyn supports power sampling of any source as long as voltage and current are within the boards limits.  These limits depend on your board configuration and can be found by investigating the "Lynsyn HW Information" dialog in the [[lynsyn_viewer]] application. 

For program counter sampling (source code correlation), the board must be an ARM Cortex A device and have a JTAG connector.  In principle, all Cortex A devices are supported (possibly with some changes to the [[JTAG device list]] file. 

The following boards are confirmed to work:
* Zedboard
* NVIDIA Jetson TX2
* Raspberry Pi 4
* Ultra96


