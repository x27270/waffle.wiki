# Lego Powered Up Medium Linear Motor 
Item# [88008](https://www.lego.com/en-us/product/medium-linear-motor-88008)

## Sensor details
* Type: 38
* Modes: 4 (3 visible)
* Speed: 115200
### Mode 0: POWER
* Raw values: -100 to 100
* SI name: PCT
* SI range: -100 to 100
* 8 bit int, 4 digits, no decimal
* 5th info byte, hex payload: 0x0, 0x50
* notes: This displays a data mode of 0 (last three bytes in header are 000), but it's showing 1 byte of speed (mode 1) and then 4 bytes of position (mode 2).
### Mode 1: SPEED
* Raw values: -100 to 100
* SI name: PCT
* SI range: -100 to 100
* 8 bit int, 4 digits, no decimal
* 5th info byte, hex payload: 0x10, 0x0
* notes: True range is greater than -100 to 100. If data byte is greater than 127, the actual data is [byte value]-minus 255.
### Mode 2: POS
* Raw values: -360 to -360
* SI name: DEG
* SI range: -360 to 360
* 32 bit int, 6 digits, no decimal
* 5th info byte, hex payload: 0x8, 0x0
* notes: although raw has a specified range of 0 to 360, it will continue counting degree of rotation beyond this - I have not tested the bounds of the actual raw values, but so far I have tested to over 12,000,000 degrees. Based on this, I would say that the theoretical max value is probably the real maximum value, so the bounds are likely −2,147,483,648 and 2,147,483,647
### Mode 3: TEST
* Raw values: -100 to 100
* SI name: TST
* SI range: -100 to 100
* 5x 16-bit int, 6 digits, no decimal
* 5th info byte, hex payload: 0x0, 0x0
* notes: In this mode, there is a unique, long data structure that is supposedly used in manufacturing tests. Without sending any data to the sensor in this mode, it defaults to a speed byte followed by what appears to be a direction-of-rotation byte, 0x00 for clockwise and 0xFF for counterclockwise (when viewed from the front of the motor)
### Observations:
* There's what seems to be an unknown 4th master parameter message (0x5F with hex payload of 00 00 00 10 00 00 00 10) right after SPEED message
* After last info byte for mode 0, there's a 0x88, 0x6, 0x6, 0x0, 0x77 message before the ACK is sent by the device