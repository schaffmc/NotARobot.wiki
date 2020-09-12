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

An important ramification of this method is that if the code in the FOR loops gets too complicated, the time it takes to get through an iteration gets longer, and therefore the less samples of the Pulse Sensor you'll be able to get within the span of a single heartbeat. Since we're trying to find where a heartbeat is happening real-time, that means we need to do that in that very same FOR loop that we want to be relatively fast and uncomplicated; it limits how fancy we want the math to get. 

Another timing note -- Phillips Hue are slooooow. I _had_ to use two bulbs in alternation for this to run fast enough. (Thanks to my husband for having that idea when one lightbulb wasn't moving fast enough for me.)

## Detecting a Heartbeat
This was the part of the project that took the most amount of math/figuring/tuning. I'll leave the code to the script itself but say that generally, the strategy is this:

1. Read the ADC voltage
2. Look at the ADC voltages that we've seen recently (within the last two heartbeats) and determine Recent Max, Recent Min and -- most importantly -- Moving Average. 
3. Compare the most ADC voltage (lets call it Vnow) with the Recent Max (Vrmax) and Moving Average (Vmave). If that Vnow falls considerably above Vmave -- assume its a heartbeat. I spent time trying to dial in what "considerably" meant, and for me and my setup, very reliably a Vnow > **.5***(Vrmax - Vmave) + Vmave was a heartbeat. 

## Example Software Output
![image](https://user-images.githubusercontent.com/33561169/92988483-cec17e80-f480-11ea-96e7-9219704b22ef.png)