# nsa-uno-website wiki!

## Introduction
nsa-uno-website is the repository for the website for the NSA UNO project. 

To build the project you will need to have a database called "nsa-uno-db" set up with the following tables:

* event with the columns: id, time, type
* eventtype with the columns: id, type
* login with the columns: id, username, password

You will also need to have a server which can run PHP.


***And here is the wiring:***

![diagram of our build](http://i.imgur.com/8Hdukd3.png)

## The code
The project contains 3 arduino (.ino) files:

* [nsa_arduino.ino](https://github.com/LengCorp/nsa_arduino/wiki/nsa_arduino.ino) - The base file, containing the basic logic, and initialization.
* [oregon.ino](https://github.com/LengCorp/nsa_arduino/wiki/oregon.ini) - Contains the functions needed to communicate using the oregon protocol on 433mhz radio frequency
* [alarm.ino](https://github.com/LengCorp/nsa_arduino/wiki/alarm.ino) - The logic for the magnet sensor. 

## Basic concept
This project is supposed to work as an wirelesss alarm unit that, every 4 seconds, sends an [oregon](https://github.com/LengCorp/nsa_arduino/wiki/oregon.ini) message that represents the state of the alarm. 

### There are two states:
* 90 degrees - Meaning the alarm is untriggered and fine.
* -27 - the alarm is triggered. 

### The magnet sensor
The magnet sensor ([alarm.ino](https://github.com/LengCorp/nsa_arduino/wiki/alarm.ino)) is only supposed to go off when the magnet is removed from the sensor, meaning the alarm would not go off just by the door being in *open* state (or going from *open* state to *closed* state). It goes off only when the door/hatch/what_ever is going from *closed* state to *open* state. 