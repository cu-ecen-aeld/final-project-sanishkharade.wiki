# Overview
This page provide's an overview of Sanish Kharade's contribution to the AESD Final Project - **Password Authetication using Custom UART Driver**

# Video Outline
See the video [here](https://youtu.be/W2ZhUdmGEBI)

This video demonstrates:
* Overview of the project
* Beaglebone Black Hardware Bringup with Buildroot
* Applying UART patch
* UART driver implementation
* GPIO driver integration

## Challenges
The challenges I faced while working on this project were:
* Implementing the custom UART driver -> The board was not able to map the software driver to the UART hardware. This was finally achieved by modifying the patch file and adding the `compatible` string.
* Integrating the individual modules in the system took some time in the end.

## Lessons Learned
My key learnings from this project were:
* Platform driver functionality and integration with hardware.
* Creating a custom buildroot build system and adding multiple packages to the root file system.





