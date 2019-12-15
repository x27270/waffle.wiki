# Lego Powered Up Color & Distance Sensor 
Item# [88007](https://www.lego.com/en-us/product/color-distance-sensor-88007)

## Sensor details
* Type: 37
* Modes: 8
* Speed: 115200
### Mode 0: Color
* Raw values: 0 to 10
* SI name: IDX
* SI range: 0 to 10
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0xC400
* notes: This mode does not appear to exist as specified. Placing the sensor in this mode gives a payload of mode 1 data followed by mode 2 data. The difference between those two modes is the LED color; white is WHITE for this mode, while modes 1 and 2 show green. Any count increment in this mode is also visible in mode 2.
### Mode 1: PROX
* Raw values: 0 to 10
* SI name: DIS
* SI range: 0 to 10
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x5000
* notes: Range appears to be about 0.25" to 7" in fair, indoor lighting for lighter objects. Range 1" to 3" for non-reflective black objects with a value of 5 being the lowest achievable value. LED lens emits GREEN in this mode. 
### Mode 2: COUNT
* Raw values: 0 to 100
* SI name: CNT
* SI range:  0 to 100
* Format: 32 bit int, 4 digits, 0 decimals
* Fifth data byte data: 0x0800
* notes: Although raw value range is from 0 to 100, I observed that you can exceed 100 and the counter continues reliably up to 35,620 (it could probably go higher but this is untested). The device emits GREEN while in this mode, and the count seems to be incremented only when something enters the field of view of the sensor, even if it is left there for some time. Range appears to be about 1.5." The count is maintained while the sensor is on even if modes are switched to. Count is not incremented while in other modes except for mode 0.
### Mode 3: REFLT
* Raw values: 0 to 100
* SI name: PCT
* SI range: 0 to 100
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x1000
* notes: Although I don't have a solid test to put to this mode, it does appear to increase in value with the amount of light reflected back at it. The LED lens emits RED in this mode.
### Mode 4: AMBI
* Raw values: 0 to 100
* SI name: PCT
* SI range: 0 to 100
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x1000
* notes: LED lens emits BLUE in this mode. As you might expect, the more light directed into the sensor, the higher the value. I couldn't get to 100 though, even with an flashlight pointing directly into the device.
### Mode 5: COL O
* Raw values: 0 to 10
* SI name: IDX
* SI range: 0 to 10
* Format: 8 bit int, 3 digits, 0 decimals
* Fifth data byte data: 0x0004
* notes: The default data sent by the sensor in this mode is a single byte, 0xFF, which is outside the 0 to 10 range. By default, the LED lens is off. I'm assuming this mode is for making the LED lens emit certain colors of light. I tried sending single bytes and three-byte messages to the sensor to no avail, so I'm not yet sure what data needs to be sent to make something happen. There might be brightness values associated with the color so it'd be 2 bytes, but this is untested.
### Mode 6: RGB I
* Raw values: 0 to 1023
* SI name: RAW
* SI range: 0 to 1023
* Format: 3x 16 bit int, 5 digits, 0 decimals
* Fifth data byte data: 0x1000
* notes: This mode seems to perform exactly as advertised, outputting red, green, and blue 16-bit integer values based on the color detected by the device.
### Mode 7: IR Tx
* Raw values: 0 to 65535
* SI name: N/A
* SI range: 0 to 65535
* Format: 16 bit int, 5 digits, 0 decimals
* Fifth data byte data: 0x0004
* notes: I am not aware of what this mode does.
### Observations:
* There is a message that looks like it's a 6th info message for mode 0. It repeatably precedes the ACK byte. It's 0x88 06 4F 00 3E.
* There seems to exist a 4th device-level parameter with header 0x5F and hex bytes 00 00 00 10 00 00 00 10
* There are three "hidden" modes in this sensor - "debug," "calib," and "spec 1." For each, the info byte number follows standard numbering, but with 0x20 added to it. For example, the format info byte number is 0xA0 instead of 0x80.
* Data messages with headers ending 000 should be mode 0, but appear to show PROX (mode 1) as the first byte followed by COUNT (mode 2) padded to the length of 2^3 (8).
* I have been able to get this port characterized and in operational mode 3.7 seconds from reset
* Sending a header 0x44 with a payload of 0xEFEFEF and a valid checksum will reset this sensor for some reason
* I'm starting to think that mode 0 is more of a catch-all for a given sensor.