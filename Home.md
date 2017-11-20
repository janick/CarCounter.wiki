I wanted to collect hard data on the day-to-day traffic on my single-lane street. I set out to find a low-cost way to automatically detect cars, direction of travel, and travel speed. I initially considered a microwave (aka radar gun) approach, but it proved to be too costly or for much lower speed than what I needed (up to 40mph).

I decided to explore a pressure based system, like the old bell triggers in full service gas stations. By laying two hoses across the street with a known gap, I could easily compute the speed of vehicles as they roll over the hoses.

One of the key design constraints is the very short time required for a car to cross the space between the two pressure hoses. Using a 1ft separation, a car traveling at 15mph will cross that gap in 45ms.

**Pressure Sensor**

I used two MPS20N0040D-D pressure sensors. [This blog](http://langster1980.blogspot.com/2014/11/how-to-use-pressure-sensor-with.html) helped with the initial concept. I used a simpler non-inverting amplifier. I designed a 5V prototype board to hold the sensors and amplifiers.

![Schematic](https://i.imgur.com/I36U3u1.png)

![Populated PCB](https://i.imgur.com/k5WfGcb.jpg)

***ADC***

As I did not have an ADC in hand, I used a Teensy 2.0 to perform the analog-to-digital conversion. All it does is sample the two analog signals, then send the sampled values, along with a timestamp, on its Serial1 output (see the Dumb_ADC sketch). At 16MHz, it can sample both pressure hoses once every millisecond, plenty to detect cars traveling up to 60mph.

A better long-term solution would be to use a two-channel ADC chip on the pressure sensor board.

***Processing***

The data processing is done by a [Next Thing Co.'s C.H.I.P. computer](http://www.chip-community.org/index.php/Main_Page). At 1GHz, it has plenty of processing power to process the data in real-time. 

It receives the pressure sensor data via its UART1 Rx input which, thankfully, is 5V-tolerant. However, to ensure the CHIP boots unimpeded, I have to delay the sample data stream by some time (30 secs) before sending data to the UART1 Rx pin. Using a prototyping cape board, I mounted the Teensy 2.0 on the CHIP headers, using its 5V output to supply both the Teensy 2.0 and the analog sensor board.

![Complete System](https://i.imgur.com/5Q4bpFQ.jpg)

From there, it is a "simple" matter of programming to monitor the data stream, recognize pressure increases, and translate those increases into direction of travel and speed. I even added a measure of the wheel base just for fun. Note: the caption in the picture below should say "12in @ 48ms".

![Analysis](https://i.imgur.com/Jh37LjE.png)

Because the CHIP has integrated Wifi networking, it is connected to my home Wifi, allowing me to work on the software wirelessly from the comfort of my home while the entire apparatus sits by the roadside. Eventually, the traffic data will be automatically uploaded to Dropbox on an hourly basis for safe-keeping.

![Roadside](https://i.imgur.com/8aV5SUc.jpg)
