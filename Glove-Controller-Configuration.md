The glove controller has an ATMega328 chip, which can be reprogrammed from the Arduino IDE by targetting the **Arduino Nano** board and (unusually), the **ATmega328P** processor (_not_ the "old bootloader" which is more common in imported clone boards)

It uses an [HC-08 Bluetooth module](http://www.hc01.com/products/6/), which is Bluetooth v4.0/BLE compatible, and also has a serial "passthrough". In order to retrieve and/or change the default values from the HC-08, I first uploaded code to be able to pass AT commands from the serial monitor through to the BlueTooth module:

```
#include <SoftwareSerial.h>

SoftwareSerial mySerial(11, 12); // RX, TX

void setup() {
  Serial.begin(9600);
  Serial.println("Enter AT commands:");
  mySerial.begin(9600);
}

void loop() {
  if (mySerial.available())
    Serial.write(mySerial.read());

  if (Serial.available())
    mySerial.write(Serial.read());
}
```
Having done that, I could retrieve information about the glove (remember to set "No line ending" in the serial monitor) by issuing the command `AT`:
```
OK
```
To find further information, issue `AT+RX`:
```
Name:
Role:Master
Baud:9600,NONE
Addr:F8,33,31,A4,0C,EC
PIN :000000
www.hc01.com
www.hc01.com
www.hc01.com
```
If desired, change the name of the interface by issuing `AT+NAME=Glove`:
```
OKsetNAME:Glove
```
The BLE Search UUID can be retrieved using `AT+LUUID=?`
```
OK+LUUID=FFF0
```

The BLE Service UUID `AT+SUUID=?`
```
OK+SUUID=FFE0
```

And the BLE Characteristic UUID `AT+TUUID=?`
```
OK+TUUID=FFE1
```