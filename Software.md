Everything is done in Python. 

## Pimoroni Breakout Garden
My code is dependent on some Pimoroni GitHub repos which install appropriate libraries for the Breakout Garden and breakouts:
1. Breakout Garden: https://github.com/pimoroni/breakout-garden
2. ADS1015 ADC: https://github.com/pimoroni/ads1015-python
3. 5x5 RGB LED matrix: https://github.com/pimoroni/rgbmatrix5x5-python

These need to be installed and working correctly before the code in the code repository will work.

## Commanding Phillips Hue lightbulbs
Phillips Hue lets you access their lights through an RestAPI. I used this link to get me to the point where I could command my lights via Python 
on my RPi: https://developers.meethue.com/develop/get-started-2/.

Every message to the Hues will require a bridge IP address, a Phillips Hue-assigned username (a very long string of characters) and likely the number assigned to the bulbs you are trying to command.

These four things need to be updated in my uploaded Python code. I wasn't planning on sharing the code with anybody, so I had these things hardcoded throughout.

Note: I kept running into some difficulty in commanding the Hue bulbs at all -- it turned out to be that my computer and the Hue Hub were operating on different wi-fi networks. They apparently need to be on the same wifi network to talk to each other. 
