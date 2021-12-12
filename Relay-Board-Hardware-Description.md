# Relay Board Hardware Description
## _Relay Controller_
The **Relay Controller** is an open-source addition to the Zigbee Expansion Cape that allows a serial SPI connection to activate a series of relays. There are two banks of relays, four high-power 10A 12v automotive relays and 4 low power 500mA solid state relays. This board can be stacked with up to 3 additional duplicate boards for control of up to 32 relays from one serial connection by utilizing hardware address header pins.
## Development
The Relay Controller cape was originally developed by a group of Iowa State Students for their senior design project as a stretch goal.  The hardware was developed using KiCad, an open source PCB development tool.  The board is currently on its first revision

## Technical Specification
- Microcontroller: MCP23S08 I/O expander
- Operating Voltage: 3.3 Volts
- SPI: 1
- LEDs: 10 (12v, 3v3, GPIO 0-7)

Note: This board is intended to be mounted with a Zigbee Cape. This board has an on board power supply sourced from the 12V DC input header. It can supply 3v3 to the Zigbee Cape. If 12v is not available, it can be fed by the Zigbee Cape, however the high power relays will not be active without 12v power.

Note: that solid state relays are being used to trigger the high-power relays, so triggering requirements are identical for all GPIO pins. Cycle time combines, so allow at least 3+15ms for the high power relays to turn on. The coil power is 3mA for each solid state relay, plus 10mA for the indicator LED on low power outputs. This current is sourced by the decoder chip. The decoder chip must source the 3mA for the solid state relays to activate, and the 12v rail must source the 85mA for the relay coil and 15mA for the LED. Theoretical maximum power consumption from 12v rail is ~500mA with all outputs active. This leads to a total power consumption of 6W, with 1W being dissipated in each high power relay coil.

The general layout of the board aims to keep the 12v components far from the 3v3. The 4 low power and 4 high power relays can be seen grouped together for ease of debugging. Trace widths are sized to support 10A maximum for high power relays on 1oz copper with only 10-15*C thermal rise. If higher power output is desired, 2oz copper board and a different SKU relay can be chosen to allow up to 20A of switching current. 

## Updates needed
- Change high power relay schematic to connect both relay outputs in parallel
- Add flyback diode polarity silkscreen marking

## Pin Mapping
|Pin Name |	 Header Pin #	| MCP23S08 I/O Expander Pin #|	Function|
|-------|------|--|--|
|DGND	|1-2,43-46|	9	|Grounding pins.|
|VDD_3v3	|3-4|	18	|Voltage source/ Voltage pass-though|
|GPIO_48	|15	|~|	Chip Select|
|SPIO_CS0	|17	|7|	SPI output Chip Select|
|SPIO_D1	|18	|2|	MOSI|
|SPIO_D0	|21	|3|	MISO|
|SPIO_SCLK	|22	|1|	CLK|
|GPIO_117	|25	|~|	Chip Select|

|     Pin Name                            |     MCP23S08     I/O Expander   Pin #    |   Header Pin #    |     Function                                             |
|-----------------------------------------|------------------------------------------|---------------------------------------|----------------------------------------------------------|
|     SPIO_SCLK                           |     1                                    |     22                                |     Serial clock   input.                                |
|     SPIO_D1                             |     2                                    |     18                                |     Serial data   input.                                 |
|     SPIO_D0                             |     3                                    |     21                                |     Serial data   output.                                | 
|     A1                                  |     4                                    |     ~                                 |     Hardware   address input. Biased externally          | 
|     A0                                  |     5                                    |     ~                                 |     Hardware   address input. Biased externally          |
|     RESET                               |     6                                    |     ~                                 |     Ground to   reset. Power cycle chip.                 |   
|     GPIO_117                            |     7                                    |     25                                |     Chip Select   input.                                 |   
|     INT                                 |     8                                    |     ~                                 |     Not used.                                            |   
|     DGND                                |     9                                    |     1-2,43-46                         |     Grounding   pins.                                    |   
|     Relay_##                            |     10-18                                |     ~                                 |     Relay   activation. Active High to enable output.    |   
|     VDD_3v3                             |     18                                   |     3-4                               |     Power input.                                         |   

|     Pin Name                           |     GPIO #    |     pin #    |     Relay         |     Load Voltage     |     Load Current    |     Cycle time max On/(Off)    |     Coil power    |
|----------------------------------------|---------------|--------------|-------------------|----------------------|---------------------|--------------------------------|-------------------|
|     GPIO_0                             |     0         |     1-2      |     A41AS12VDC    |     120VAC/28VDC     |     10A             |     18ms (7ms)                 |     100mA         |
|     GPIO_1                             |     1         |     3-4      |     A41AS12VDC    |     120VAC/28VDC     |     10A             |     18ms (7ms)                 |     100mA         |
|     GPIO_2                             |     2         |     5-6      |     A41AS12VDC    |     120VAC/28VDC     |     10A             |     18ms (7ms)                 |     100mA         |
|     GPIO_3                             |     3         |     7-8      |     A41AS12VDC    |     120VAC/28VDC     |     10A             |     18ms (7ms)                 |     100mA         |
|     GPIO_4                             |     4         |     9-10     |     AQY282EH      |     60V              |     500mA           |     3ms (2ms)                  |     13mA          |
|     GPIO_5                             |     5         |     11-12    |     AQY282EH      |     60V              |     500mA           |     3ms (2ms)                  |     13mA          |
|     GPIO_6                             |     6         |     13-14    |     AQY282EH      |     60V              |     500mA           |     3ms (2ms)                  |     13mA          |
|     GPIO_7                             |     7         |     15-16    |     AQY282EH      |     60V              |     500mA           |     3ms (2ms)                  |     13mA          |

|     Silkscreen   text                  |     Name           |     Description                                                                                                                                                         |     Comments:      | 
|---------------|-------------|--------|----------------------|
|     JP101                              |     Power Share    |     Bridge 3v3   header to 3v3 rail. Allows power to be sourced from host board (100mA max),   or if 12v rail is powered, 3v3 can be shared to daughter boards (1A).    |     High power   outputs will not be active without 12v power.    |  
|     JP102                              |     A1_Select      |     Hardware   address selection. Tie low (0) Tie high (1)                                                                                                              |                                                                   |  
|     JP103                              |     A0_Select      |     Hardware   address selection. Tie low (0) Tie high (1)                                                                                                              |                                                                   |  
## Schematic
![Beaglebone_Header_Pin_Connections](uploads/e11c5bf04b40f712176e664b2b1f17f2/Beaglebone_Header_Pin_Connections.png)

![SPI_Decoder](uploads/39a3ed939bdbca0328729baf61324da8/I2C_Decoder.png)

![12v_to_3v3_Power_Schematic](uploads/acce69be7bada5a76844c874f64cf0a8/12v_to_3v3_Power_Schematic.png)

![12v_High_power_relay_Schematic_](uploads/0044123c53c72a5272eadb691584492a/12v_High_power_relay_Schematic_.png)

## Layout
![Layout_Red](uploads/9d6f20f60154d220e00dabb057fd3238/Layout_Red.png)

![Layout_Green](uploads/cd874065b7dd674d5724eb361f7bd805/Layout_Green.png)