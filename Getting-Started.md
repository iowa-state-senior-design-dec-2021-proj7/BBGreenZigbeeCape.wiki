This BeagleBone Cape IoT project is completely open source and available for anyone to
jump in where we left off. As previously mentioned, this project is intended to lay the foundation
to any future IoT project where a user wishes to utilize Zigbee with the BeagleBone platform. To
reach parity with what we have set up to demo you are going to need to set up and implement the
hardware and the software as enumerated below.

1. Setup
	1. Acquire the hardware
	2. Install Development Environments
	3. Download Resources
2. Hardware
	1. Design Cape
	2. Design Daughter Boards
	3. Order Parts
	4. Assemble boards
3. Software
	1. Setup Zigbee projects for the CC1352P
	2. Setup the BeagleBone
	3. (Optional) Setup web server / IoT Endpoint
4. Using Your Devices
	1. Understanding the Platform
	2. Using the Zigbee Devices
	3. Using the BeagleBone

---

## 1 - SETUP
Before you can get going on your own BeagleBone Zigbee IoT project, you will need to
do some preparatory work.

### 1.1 - Acquire the Hardware
A number of devices are used to develop and test your custom design and those
should be ordered early to ensure that you can begin programming them ASAP.
### 1.2 - Install the Development Environments
The BeagleBone will need to be programmed with Cloud9 IDE. Cloud9 is a built
in IDE that can be accessed from the local server hosted by the BeagleBone itself. It is
recommended to follow the setup instructions here:
[Beagleboard: Getting Started](https://beagleboard.org/getting-started)
The CC1352 microcontrollers will be programmed using TI’s Code Composer Studio. This will need to be downloaded and installed on your local machine. There are additionally a number of packages used for the projects specifically, you will be prompted to download these automatically if you try to import a sample project from the
device explorer for the CC1352. Note, all required dependencies are included in project
files or from a TI resource.
### 1.3 - Download Resources
Clone the source code for all of the projects used in this demonstration from the project's GitHub. There should be 2 Code Composer projects, one Cloud9 project, a Java SpringBoot project, and a React project. The last two are optional and are only used for demonstration purposes. Make sure you can build the two Code Composer projects at this point.

---

## 2 - HARDWARE

### 2.1 - Design Cape
The Cape will utilize the CC1352P microcontroller to allow the Cape to
communicate with the BeagleBone over UART and additional Zigbee devices over
Zigbee. The Cape will also utilize a series of buttons and LEDs to allow for an easier user
interface for users and developers. The CC1352P microcontroller can be programmed
using the onboard JTAG connector.
### 2.2 - Design Daughter Boards
A switchboard and relay-board were created to demonstrate a use case for this
system. The switchboard had a switch for each relay on the relay-board. In order to
simplify the design, the daughter boards were attached to the Zigbee Cape through the
use of headers. This design allowed us to only need one Zigbee circuit to work.
### 2.3 - Order Parts
The parts for the BeagleBone and daughter boards were ordered through a
combination of Digi-Key and Mouser. Due to the current parts shortage it was critical to
order parts ahead of time to make sure that the parts were available when designing and
ordering the boards. Additional quantities of critical and low stock components were
ordered in the case that they went out of stock and an additional revision was needed. All
boards were ordered with default settings through JLCPCB. The Bill Of Materials can be
found within the design folders, or generated from the KiCad Project.
### 2.4 - Assemble boards
The boards and parts were bought separately so they needed to be assembled in
the lab. Due to the size and type of components, reflow soldering was chosen to simplify
the process. For the 0402 SMD parts, and the Zigbee chip itself, on the Zigbee Cape a
microscope was used. It is advisable to order solder mask stencils if choosing to reflow.
The switch board is mostly surface mount parts but these can be installed with the help of
a magnifying glass, or with the use of a reflow oven. The relay board has many
through-hole parts and can be hand soldered in less than two hours. It has 0804 parts but
they are spaced well and are not hard to work with if you do them first. Be careful of the
orientation of the protection diodes, as they are easy to install backwards. It is advisable
to assemble at least one of each board, and at least two Zigbee boards the full wireless
capabilities are to be realized.

---

## 3 - SOFTWARE

### 3.1 - Setup the Zigbee Projects for the CC1352
The CC1352 is a microcontroller being used to read sensor data, as well as
communicate with the BeagleBone over UART. There will be two separate devices, the
Cape and a sensor tag, that will communicate over Zigbee and have separate (although
similar appearing) projects. Once you have downloaded the resources from our GitHub
page, you should open up Code Composer Studio and add these two projects as Code
Composer Projects. You should be prompted to download the proper resources, make
sure you install these and are able to build the project. To flash the launchpad device, you
will need to connect it to your computer with a USB cable, build the project, and select
flash. If the project is not automatically selected as active then you may need to run as
debug first. To run the sensor tag project, you will need to attach the JTAG connector to
the sensor tag and the JTAG connector on the launchpad closer to the USB. Also make
sure to remove the jumpers that would be programming and powering the launchpad’s
onboard microcontroller. To view the UI for the sensor tag, connect the pins for RX to
TX and vise-versa. The connection for the sensor tag should look like this:
Launchpad (left) with CC1352 Sensor tag (right)
connected with JTAG and UART jumpers
### 3.2 - Setup the BeagleBone Green
To set up the BeagleBone Green, follow TI’s Getting Started instructions
provided at [Beagleboard: Getting Started](https://beagleboard.org/getting-started). Be sure to follow the instructions for
flashing the BeagleBone’s onboard eMMC memory (found at [E-Linux: BeagleBoneBlack - Flashing eMMC](http://eLinux.org/Beagleboard:BeagleBoneBlack_Debian#Flashing_eMMC)), and install a
`Flasher` version of the Debian Linux image (found at [Beagleboard: Latest Images](https://beagleboard.org/latest-images)). After the BeagleBone is successfully flashed and
powered on, go to http://192.168.7.2 (the IP address the BeagleBone reserves for itself it's it's connected to your computer via USB) to access the Cloud9 IDE. This will be used to
access the BeagleBone’s terminal and run any project files. Using the terminal, update
your BeagleBone following TI’s Upgrade instructions provided at
[Beagleboard: Upgrade](https://beagleboard.org/upgrade). After updating is completed (this can take anywhere from 15 - 30 minutes), create a folder in the main directory of the Cloud9 IDE
and copy the files from the `firmware/BeagleBone` GitHub directory on the project repository into
the new folder on the BeagleBone. After this, inside the `app` directory, run the file
`main.js`.
### 3.3 - (Optional) Setup web server / IoT Endpoint
At this point, the BeagleBone Green is setup to get data over UART4 from the Zigbee cape, and the following steps are to set up our projects demo.

In order to view the data that is being captured by the BeagleBone, you’re likely
going to need a database with a server to interface with. Included in our repo in the
software directory will be two projects, a web server and a web app. These projects are
example projects you could base your project on or use to verify everything is working as
intended.
To set up the web server application you’ll need to open up the given SpringBoot
project in Eclipse or IntelliJ IDE. After this, install any Maven dependencies used by this
project (this will most likely happen automatically) and configure the MySQL database
location in `src/main/resources/application.properties`. A placeholder configuration exists
that will get you started, but configure the MySQL database endpoint as needed. After the
configuration has been verified, run the startup file `WebHostApplication.java`. This will
run the SpringBoot instance, connect to the specified database, and create a HTTP
endpoint for the UI application to connect to. To check that the project is running
correctly, a landing page will be live at [LocalHost:8080](http://localhost:8080/).

To run the UI web application you will need to open up the React project and
make sure Node.js is installed on your machine. We recommend opening the project with
VSCode and opening a terminal, but any command line will work. Start by running the
command: `npm install` followed by `npm start`. At this point the server hosting
the web page should be live at [LocalHost:3000](http://localhost:3000/)

---

## 4 - USING YOUR DEVICES

## 4.1 - Understanding the Platform
In order to get a better understanding of how the Zigbee network is configured, We
recommend opening the device’s user interface. You should already have your
device plugged into the computer for programming by interfacing through the launchpad.
You should be able to find the serial port being used by your computer and monitor it
using a program such as PuTTy on windows or screen on Linux machines. You will need
to set the baud rate to 115200. If your program is running correctly you should see a UI
with the title `Sample Serial UI for the Sensor Tag`.

In order to understand how the devices communicate with each other, it’s
important to understand the structure of a Zigbee network. At a high level, the network is
made up of a Coordinator, Routers, and End Devices. You can think of the coordinator as
your WiFi router, the center aggregating device that creates the network and knows all of
the connections. The Cape will take the role of the coordinator (ZC), and the sensor tags
will take the role of the end devices (ZED). There can be a number of end devices but
they will not create or repeat a network unlike in a mesh network. Each device is given a
short address which will be reported in each transmission to help identify the source.
## 4.2 - Using the Zigbee Devices
Once the projects are flashed and running correctly we can connect the devices
and begin sending data. As mentioned in the previous section, the Cape will be a
coordinator and the Sensor Tag will be an end device. To get the coordinator on the
network you should open the device’s UI, use the arrow keys to change the menu option
to `Commision`, and press Enter. You should see a 3 minute countdown start and the
network is now accessible. Repeat this process on an end device and you should see the
status change to `Discovering`, and then to `In The Network`. If it goes back to
`Initialized` or `Discovering`, there may be something wrong with the configuration or
the hardware. Once the end device is in the network, you should see a green LED on the
board turn on to verify an active connection. Also, each network is randomly assigned an
ID displayed as `PID`. This value will be the same for all devices on the network. At this
point you are good to go! There is no more setup needed to send data, your sensor will
automatically start collecting and sending information as configured in the project you
uploaded. Additionally, any end device will automatically attempt to reconnect to a
previously connected network, if you wish to reset a connected network on either device
you can choose the `Reset` menu option on the UI and even specify a PID to join.
## 4.3 - Using the BeagleBone
The BeagleBone is the most customizable part of the system. For our example,
we have set up a web server that communicates with the BeagleBone over a websocket,
but you should build onto the BeagleBone project as your needs desire. What you should
know is that the BeagleBone will communicate with the Cape over a wire UART
connection via the pin headers it will be connected to. On startup, the devices will
automatically connect and transmit data when it comes available.
