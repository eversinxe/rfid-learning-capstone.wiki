# Deliverable 1

### Building the breadboard

- first i got all the parts and set up the raspberry pi to the breadboard to the RFC scanner via jumper wires. 
- below is a template i used. In the image you can see that the jumper wires are line up with the RFID scanner. 
- i included an LED light that acts as actuator, in which blinks when the RFID is successfully scanned. 

![DIY-RFID-Doggy-Door-Circuit-Schematic-w_-LED_Fig1](https://user-images.githubusercontent.com/45649109/137234064-5d3446ce-c716-4fcc-a223-0c13da1046ab.png)

### enabling SPI

- The first step is to enable SPI on the Raspberry Pi. 
- Open terminal and type the following command to open the configuration window:

    `sudo raspi-config`

- Select Interfacing Options --> P4 SPI 
- A window will pop up with enabling the SPI interface - select yes
- reboot

### Installing packages

- download python 
- for a reason for when we clone a github - we are going to use python 2

    `sudo apt-get install python2.7-dev`

- clone the following repository 

    `git clone https://github.com/lthiery/SPI-Py.git`

- this repository is used to interact with the RC522 module which will be able to read the UID code
- install the rc522 library with the following command:

    `sudo python setup.py install`

### Configuring the file Read.py

