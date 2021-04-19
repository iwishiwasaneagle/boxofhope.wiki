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

## Switch

```bash
# switch -> RPi physical pins
# pull down resistor used 
Switch+ -> VCC -> 4
Switch- -> GPIO_18 -> 12
        -> resistor -> GND -> 6
```

## Indicator LED

```bash
# indicator LED -> RPi physical pins
LED+ -> GPIO_22 -> 15
LED- -> GND -> 6
```

## UV LED

```bash
# UV LED -> RPi physical pins
# current limiting resistor used 
LED+ -> resistor -> VCC -> 4
LED- -> FET_D 
        FET_S -> GND -> 6
        FET_G -> GPIO_27 -> 13
```

## IMPORTANT

All components need to share a common ground! Otherwise, damage will occur. 

## YouTube Tutorial

If you need more help with setting up the hardware for your own Box of Hope, check out out Hardware Setup Tutorial Video on [YouTube](https://youtu.be/WkomsW2hfIU).


[pn532tutorial]: https://blog.stigok.com/2017/10/12/setting-up-a-pn532-nfc-module-on-a-raspberry-pi-using-i2c.html

