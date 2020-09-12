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

## Timing
The code is well-commented, so I won't go through it in detail here. 

But, I do want to cover one thing specifically in how it works: while the ADC is set to sample the pulse sensor at 1600Hz -- the Python code cannot possibly read off the ADC anywhere near that fast. In fact, rather than having Python sample from the ADC every X seconds -- which it is NOT good at doing -- I wrote a big FOR loop and at the beginning of each iteration, it reads the data off the ADC and records the time it took the data. 

An important ramification of this method is that if the code in the FOR loops gets too complicated, the time it takes to get through an iteration gets longer, and the less of 

##Detecting a Heartbeat
This was the part of the project that took the most amount of tuning. 