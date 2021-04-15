# Hardware

## Wiring diagram

![Wiring Diagram](https://github.com/iwishiwasaneagle/boxofhope/blob/6f8a493d74279dbf4d17a877ec3cb5c7f68b290c/images/box_wiring.png)

## PN532 NFC Reader

As per [blog.stigok.com][pn532tutorial]


```bash
# PN532 module -> RPi physical pins 
GND -> 6
VCC -> 4
SDA -> 3
SCL -> 5
```


[pn532tutorial]: https://blog.stigok.com/2017/10/12/setting-up-a-pn532-nfc-module-on-a-raspberry-pi-using-i2c.html