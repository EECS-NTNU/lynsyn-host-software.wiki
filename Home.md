# The Lynsyn Power Measurement Units

Lynsyn is a power measurement device designed to perform power profiling of applications running on ARM Cortex A based systems.  Although designed for ARM systems, it can be used as a generic power profiling tool. Lynsyn is fully compatible with widely used development platforms such as the Zedboard, the NVIDIA Jetson TX2 and the Raspberry Pi 4. 

## Features

* Several independent power sensors
  * 3 for Lynsyn Lite (each measures both voltage and current)
  * 7 for Lynsyn (current only)
* Correlates power measurements with source code by sampling program counters over JTAG
  * JTAG sampling supports ARM Cortex A cores
* Can sample continuously with up to 10kHz sampling frequency
* Can be used as a generic remotely controlled current/voltage meter
* Can be used as a generic USB JTAG programmer with Xilinx Vivado tools.
* Includes open source software that samples and visualises the results

This wiki explains both the hardware boards that exist and the accompanying software.  If you are new to Lynsyn and its software, we recommend you to first go trough the guide explaining the task you are interested in. 

## General Information

* [[Target Platform Information]]
* [[Installation]]:
  * [[Installing on Linux]]
  * [[Installing on Windows]]
* [[Lynsyn Hardware]]
* [[Lynsyn Software]]

## Guides

* [[General Power Measurements]]
* [[Power Profiling an ARM Application]]
* [[Measurements from the Command Line]]
* [[Lynsyn as a Xilinx JTAG Debugger]]

## Using Lynsyn for Research
If you use Lynsyn for scientific purposes, we would appreciate if you could cite the following paper:

_"Lynsyn and LynsynLite: The STHEM Power Measurement Units"_; Asbjørn Djupdal, Björn Gottschall, Fatemeh Ghasemi and Magnus Jahre; to appear in _"Towards Ubiquitous Low-power Image Processing Platforms"_; Magnus Jahre, Diana Göhringer and Philippe Millet (Editors); Springer; 2020

A preprint of this chapter can be made available upon explicit request.
