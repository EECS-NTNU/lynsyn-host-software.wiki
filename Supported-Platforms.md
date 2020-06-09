# Power Sampling

Lynsyn supports power sampling of any source as long as voltage and current are within the boards limits.  These limits depend on your board configuration and can be found by investigating the "Lynsyn HW Information" dialog in the [[lynsyn_viewer]] application. 

# Program Counter Sampling

For program counter sampling (source code correlation), the board must be an ARM Cortex A device and have a JTAG connector.  In principle, all Cortex A devices are supported (possibly with some changes to the [[JTAG device list]] file. 

The following boards are confirmed to work:
* Zedboard (Cortex A9)
* NVIDIA Jetson TX2 (Cortex A57)
* Raspberry Pi 4 (Cortex A72)
* [[Ultra96]] (Cortex A53)


