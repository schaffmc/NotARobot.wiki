# Hardware Setup
###  Raspberry Pi Setup
* Raspberry Pi 4 w/2 GB RAM
* Pulse sensor (PSA001); I got mine off Pimoroni.com but they are available on Amazon, as well. https://shop.pimoroni.com/products/pulse-sensor-amped
* Pimoroni I2C breakout garden hat -- any of these would work https://shop.pimoroni.com/?q=I2c+breakout+garden+HAT
* Pimoroni ADS1015 +/- 24V 12-bit ADC I2C breakout https://shop.pimoroni.com/products/ads1015-adc-breakout. A +/-24VDC range is overkill for the output of the pulse sensor, but it was what was easily available/implementable. 12 bit resolution worked well enough for this purpose.
* Pimoroni 5x5 LED Matrix

### Non-RPi Stuff
* Phillips Hue, hub + 2 color bulbs -- this is not strictly necessary, you could display the heartbeat on the LED matrix alone. But it's awfully cool, and a good way for me to learn about RestAPIs.
* Standard small electronics prototyping stuffs: breadboard, jumpers, soldering iron


# Software Setup
* 