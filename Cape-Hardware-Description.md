# ZigBee Cape Board

**ZigBee Cape Board** is an open source cape created to mount on the top on a BeagleBone Black.  The main purpose of this board is to allow the BeagleBone to communicate to other devices over ZigBee.  This cape was setup with the intension of communicating with the BeagleBone using UART, but it also has the hardware support to use SPI and I2C.  Along with communication over ZigBee the board also has a few LEDs and buttons to allow for the user to interact with both the BeagleBone and cape.

## Development

The BeagleBone cape was originally developed by a group of Iowa State Students for their senior design project.  The hardware was developed using KiCad, an open source PCB development tool.  The board is currently on its first revision

## Technical Specifications

- Microcontroller: 
- Operating Voltage: 3.3 Volts
- UART: 1
- I2C: 1
- SPI: 1
- LEDs: 4(One controlled by BeagleBone)
- Push Buttons: 3:(One controlled by BeagleBone)

Note: This board in intended to be mounted on top of a BeagleBone black development board.  This board does not have an on board power supply and some features may not be usable or tested without this setup.

## Pin Mapping

#### GPIO Pins

| Pin | Pin Name | Purpose |
| - | - | - |
| 8 | DIO_3 | SPI_MOSI |
| 9 | DIO_4 | SPI_CS |
| 10 | DIO_5_HP | I2C2_SDA |
| 11 | DIO_6_HP | I2C2_SCL |
| 12 | DIO_7_HP | SPI_CLK |
| 14 | DIO_8 | SPI_MISO |
| 15 | DIO_9 | UART_TX |
| 16 | DIO_10 | UART_RX |
| 17 | DIO_11 | Aux_1 - Auxiliary LED 1|
| 18 | DIO_12 | Aux_2 - Auxiliary LED 2|
| 19 | DIO_13 | Check_Error - Check Error Button |
| 20 | DIO_14 | ZigBee_HeartBeat LED |
| 21 | DIO_15 | ZigBee_Connect |
| 31 | DIO_21 | Cape_HeartBeat |

#### Other: ZigBee and JTag

| Pin | Pin Name | Purpose |
| - | - | - |
| 1 | 2_4_GHZ_RF_P | Positive 2.4Ghz ZigBee Signal line |
| 2 | 2_4_GHZ_RF_N | Negative 2.4Ghz ZigBee Signal line |
| 3 | SUB-1_GHZ_RF_P | Positive sub 1Ghz ZigBee Signal line |
| 4 | SUB-1_GHZ_RF_N | Negative sub 1Ghz ZigBee Signal line |
| 5 | RX_TX | Not sure, something ZigBee Related |
| 35 | RESET_N | Microcontroller reset line
| 25 | JTAG_TCK | JTAG_TCK |
| 24 | JTAG_TMS | JTAG_TMS |
| 26 | JTAG_TDO/DIO_26_HP | JTAG_TDO/DIO_26_HP | 
| 27 | JTAG_TDI_DIO_17_HP | JTAG_TDI_DIO_17_HP |

## Schematic

![Schematic](uploads/cd3138fd7b7b493dbe805c3f45afd825/Schematic.PNG)

![SchematicZigBee](uploads/c58b92a2f398b379f6740152bc626bac/SchematicZigBee.PNG)

![SchematicBeagleBoneHeaders](uploads/16917cfe6cbe7ebc8137a197fc65f0ab/SchematicBeagleBoneHeaders.PNG)

## Layout

![Layout](uploads/cefeab65b60ead3dcffcb746645ed355/Layout.PNG)