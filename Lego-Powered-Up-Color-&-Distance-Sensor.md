# Lego Powered Up Color & Distance Sensor 
Item# [88007](https://www.lego.com/en-us/product/color-distance-sensor-88007)

## Sensor details
* Type: 37
* Modes: 8
* Speed: 115200
* There seems to exist a 4th parameter with header 0x5F and hex bytes 00 00 00 10 00 00 00 10
### Mode 0: Color
* Raw values: 0 to 10
* SI name: IDX
* SI range: 0 to 10
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0xC400
* notes:
### Mode 1: PROX
* Raw values: 0 to 10
* SI name: DIS
* SI range: 0 to 10
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x5000
* notes:
### Mode 2: COUNT
* Raw values: 0 to 100
* SI name: CNT
* SI range:  0 to 100
* Format: 32 bit int, 4 digits, 0 decimals
* Fifth data byte data: 0x0800
* notes:
### Mode 3: REFLT
* Raw values: 0 to 100
* SI name: PCT
* SI range: 0 to 100
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x1000
* notes:
### Mode 4: AMBI
* Raw values: 0 to 100
* SI name: PCT
* SI range: 0 to 100
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x1000
* notes:
### Mode 5: COL O
* Raw values: 0 to 10
* SI name: IDX
* SI range: 0 to 10
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x0004
* notes:
### Mode 6: RGB I
* Raw values: 0 to 1023
* SI name: RAW
* SI range: 0 to 1023
* Format: 3x 16 bit int, 5 digits, 0 decimals
* Fifth data byte data: 0x1000
* notes:
### Mode 7: IR Tx
* Raw values: 0 to 65535
* SI name: N/A
* SI range: 0 to 65535
* Format: 16 bit int, 5 digits, 0 decimals
* Fifth data byte data: 0x0004
* notes:
### Observations:
* There is a message that looks like it's a 6th info message for mode 0, but it's timing (arriving at the start of a transmission) makes me think it's something else
* There are three "hidden" modes in this sensor - "debug," "calib," and "spec 1." For each, the info byte number is the standard number, but with 0x20 added to it. For example, the format info byte number is 0xA0 instead of 0x80.