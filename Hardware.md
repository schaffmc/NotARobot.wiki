###  Raspberry Pi Hardware
* Raspberry Pi 4 w/2 GB RAM. I happen to have mine in a Pibow Coupe 4 Ninja case, on standoffs and screwed down to my wooden desk...it keeps it from sliding around, which is good because I kept forgetting the pulse sensor was velcroed to me. 
* Pulse sensor (PSA001); I got mine off Pimoroni.com but they are available on Amazon, as well. https://shop.pimoroni.com/products/pulse-sensor-amped
* Pimoroni I2C breakout garden hat -- any of these would work https://shop.pimoroni.com/?q=I2c+breakout+garden+HAT
* Pimoroni ADS1015 +/- 24V 12-bit ADC I2C breakout https://shop.pimoroni.com/products/ads1015-adc-breakout. A +/-24VDC range is overkill for the output of the pulse sensor, but it was what was easily available/implementable. 12 bit resolution worked well enough for this purpose. I soldered a female right-angle header to the ADC, allowing me to plug the pulse sensor directly into the ADC.
* Pimoroni 5x5 LED Matrix  https://shop.pimoroni.com/products/5x5-rgb-matrix-breakout

### Non-RPi Hardware
* Phillips Hue, hub + 2 color bulbs -- this is not strictly necessary, you could display the heartbeat on the LED matrix alone. But it's awfully cool, and a good way for me to learn about RestAPIs. https://bit.ly/32n0Yhd
* IKEA floor lamp  https://www.ikea.com/us/en/p/solleftea-floor-lamp-with-led-bulb-oval-white-90416151/
* Standard small electronics prototyping stuffs: breadboard, jumpers, soldering iron

![image](https://user-images.githubusercontent.com/33561169/92987781-88692100-f47a-11ea-88ce-4cec6eaacd3a.png)




# Software Setup
* 