# Sensor Tag Firmware Summary

The sensor tag is a device tasked with collecting data and reporting it out into the Zigbee network. A sensor tag is made up of a controller chip compatible with zigbee and at least one sensor on a PCB. The example used in this project used the [LPSTK-CC1352](https://www.ti.com/tool/LPSTK-CC1352R) from Texas Instruments, the chip is the same as the one on the cape. 

To use our sample code with the demo board, open up the project called "Sensor Tag Project" in the firmare / daughterboard directory with Code Composer Studio. To flash to a board you will need a launch pad and a connection between the boards using a JTAG connector. Additional resources about the board can be found on TI's website in the link avoce.

## Using the Application

To use the sensor tag projecr once it is flashed to a device, you should have the serial UI opened by connecting the RX/TX from the sensor tag to the launchpad, and the launchpad pulled into a computer via usb. Find the serial port being used and set the baudrate to 115200. On the final line of the UI you should see sensor data along with the sensor's status and data value. Once the device is initilized you will see data being read a few seconds later.

The current implementation uses the onboard 3001 light sensor and reports the interger value. 