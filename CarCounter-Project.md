I live on a single-lane two-way street in the Southwest Hills of Portland, Oregon. It used to be an access road to a cottage built in the early part of the century. It does not meet municipal code and is officially unmaintained by the city. It used to be a donkey path used only by the immediate neighbors who knew this out-of-the way switch back road. But with the advent of Waze and other traffic app, it is now being used as a cut-through for rush hour traffic, truck deliveries, and other invasive vehicular traffic it wasn't designed to carry.

Before going to City Hall with out concerns, I wanted to collect hard data on the day-to-day traffic. I set out to find a low-cost way to automatically detect cars, direction of travel, and travel speed. I initially considered a microwave (aka radar gun) approach, but i proved to be too costly or for much lower speed than what I needed (up to 40mph).

I decided to explore a pressure based system, like the old bells triggers in full service stations. By laying two hoses across the street with a known separation, I could easily compute the speed of vehicles as they roll over the hoses.

One of the key design constraints is the very short time required for a car to cross the space between the two pressure hoses. Using a 1ft separation, a car traveling at 15mph will cross that gap in 45ms.

**Pressure Sensor**

I used two MPS20N0040D-D pressure sensors. [This blog](http://langster1980.blogspot.com/2014/11/how-to-use-pressure-sensor-with.html) helped with the initial concept. I used a simpler non-inverting amplifier. I designed a 5V prototype board to hold the sensors and amplifiers.

**ADC**

As I did not have a ADC in hand, I used a Teensy 2.0 to perform the analog-to-digital conversion. All it does is sample the two analog signals, then send the sampled values, along with a timestamp, on its Serial1 output. At 16MHz, it can sample both pressure hoses once every millisecond.

A better long-term solution would be to use a two-channel ADC chip on the pressure sensor board.

**Processing**

The data processing is done by a Next Thing Co.'s C.H.I.P. computer. It receives the pressure sensor data vi its UART1 Rx input which, thankfully, is 5V-tolerant. Using a prototyping cape board, I mounted the Teensy 2.0 on the CHIP headers, using its 5V output to supply both the Teensy 2.0 and the analog sensor board.


