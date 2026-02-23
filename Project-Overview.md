## Overview
This project is the culmination of previously course work and lessons. Using real hardware platform this projects aims to combine concepts learned in coursework applied to a real world project that might be implemented in a work environment. In this case a very basic Environmental Conditions Sensor System will be developed using a RaspberryPi4 board and a pH Probe Sensor interface which will take pH data, digitize it via an AFE/I2C ADC and present ADC values representing the pH of the Environment the system is monitoring. This data will then be analyzed and presented via a webserver, mimicking remote data acquisition, presentation and deployment.

<img width="752" height="512" alt="final_project_overview" src="https://github.com/user-attachments/assets/32061ccd-55f2-431c-a45f-d11fbceeb8e3" />


## Target Build System
Target build platform is Buildroot.

## Hardware Platform
Current plan is to implement design on RaspberryPi4 board that I already have. Initial setup for using with project was described in [Raspberry Pi Hardware Support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support) and additional information was gather from [rpi4_buildroot repo](https://github.com/cu-ecen-aeld/rpi4_buildroot/tree/master)

## Open Source Projects Used
I will leverage my own older open source projects both hardware and software/firmware.
- [MinipH hardware](https://github.com/SparkysWidgets/MinipHHW)
- [MinipH Firmware](https://github.com/SparkysWidgets/MinipHBFW)

## Previously Discussed Content
Planning on leveraging Assignment 9 and later code to build a Buildroot version of assignments(Originally finished as Yocto) to be run on a Raspberry Pi 4 as a real hardware test. Hopefully plug and Play I2C drivers will allow near drop in of existing sensor interface code.

## New Content
- I2C driver to interface sensor

## Shared Material
So far no other Shared Material

## Source Code Organization
Buildroot Repository will be hosted at [https://github.com/ryed5569/final-project-ryed5569](https://github.com/ryed5569/final-project-ryed5569)

AESD code will be hosted in in a repository at [https://github.com/cu-ecen-aeld/assignments-3-and-later-ryed5569](https://github.com/cu-ecen-aeld/assignments-3-and-later-ryed5569)

## Team project members:
Ryan Edwards

## Hardware Connected up
RPi4 and MinipH connected and running Daemon.
<img width="1626" height="1297" alt="RPi4_connected-MinipH_rs" src="https://github.com/user-attachments/assets/8e577583-44b0-43d9-9da2-5da3a6051bdf" />


## Schedule Page
[Schedule Page](https://github.com/users/ryed5569/projects/1/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C257466256%5D&groupedBy%5BcolumnId%5D=257466256)

## Final Project Demo Video
[Demo Video](https://drive.google.com/file/d/11F4jClmn1QWvkF2Gr3_nO22hHBXgHWwg/view?usp=sharing)