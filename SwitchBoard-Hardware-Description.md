# Switch Board Rev. 1

**The Switch Board** was designed mount on top of a Zigbee cape to add 8 different inputs through the use of a SPI IO expander.  A switch is connected to each of the 8 IO expander inputs.  An LED indicator is also connected to each of the switches.  Note the IO expander does not currently have any protection circuitry and this component can be damaged by setting the pins to outputs.

## Development

The switch board was originally developed by a group of Iowa State Students for their senior design project.  The hardware was developed using KiCad, an open source PCB development tool.  The board is currently on its first revision

## Technical Specifications

- IO Expander: MCP23S08
- Operating Voltage: 3.3 Volts
- Inputs/Outputs: 8 inputs connected to switches
- LEDs: 1 per switch + 1 power

## Updates Needed
- Change reset resistor to pulldown
- Update resistor network to protect the IO expander
- Change power LED to green

## Pin Mapping

#### GPIO Pins

| Pin | Pin Name | Purpose |
| - | - | - |
| 8 | INT | No used |
| 10 | GPIO_0 | SW_1 |
| 11 | GPIO_1 | SW_2 |
| 12 | GPIO_2 | SW_5 |
| 13 | GPIO_3 | SW_6 |
| 14 | GPIO_4 | SW_7 |
| 15 | GPIO_5 | SW_8 |
| 16 | GPIO_6 | SW_3 |
| 18 | GPIO_7 | SW_4 |

#### Other Use Pins 

| Pin | Pin Name | Purpose |
| - | - | - | 
| 1 | SCK | SPI_Interface |
| 2 | MOSI | SPI_Interface |
| 3 | MISO | SPI_Interface |
| 7 | ~CS | SPI_Interface |
| 4 | A1 | SPI Address Pin |
| 5 | A0 | SPI Address Pin |
| 6 | ~Reset | Reset Pin |
| 9 | Vss | Ground |

#### Useful Header Pins(TODO)

## Schematic

![Switchboard_Schematic](uploads/4f30bd42ef8bde0e03a0ae9c4a2889f0/Switchboard_Schematic.PNG)

## Layout

![SwitchBoard_Layout](uploads/417e7b661596a57b31f9bf4691a9e424/SwitchBoard_Layout.PNG)