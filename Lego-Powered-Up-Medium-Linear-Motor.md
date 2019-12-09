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
* notes:
### Mode 1: SPEED
* Raw values: -100 to 100
* SI name: PCT
* SI range: -100 to 100
* 8 bit int, 4 digits, no decimal
* 5th info byte, hex payload: 0x10, 0x0
* notes:
### Mode 2: POS
* Raw values: -360 to -360
* SI name: DEG
* SI range: -360 to 360
* 32 bit int, 6 digits, no decimal
* 5th info byte, hex payload: 0x8, 0x0
* notes:
### Mode 3: TEST
* Raw values: -100 to 100
* SI name: TST
* SI range: -100 to 100
* 5x 16-bit int, 6 digits, no decimal
* 5th info byte, hex payload: 0x0, 0x0
* notes:
### Observations:
* There's what seems to be an unknown 4th master parameter message (0x5F with hex payload of 00 00 00 10 00 00 00 10) right after SPEED message
* After last info byte for mode 0, there's a 0x88, 0x6, 0x6, 0x0, 0x77 message before the ACK is sent by the device