### 04/29/19 - 05/03/19
## Day One:

I finished up the electrical panel for the Rube Goldberg Vending Machine project for the most part. They key switch had not been made or installed yet so I just bypassed the key switch and connected the power supply directly to the power strip. This is fine since everything will be powered and I can work on developing the code for the project. I ran into an issue when I tried to boot up the Pi. It turns out that whatever old image was still in the pi was completely broken and would not boot. This was not really an issue in the end since I needed a new image anyways. I got a new image and then took it over to a surface tablet and a pi. The surface tablet allows the user to initialize an image. The idea is that the initialization process allows each person to pick and then install all of the libraries they need for their project quickly and easily. It also standardizes the location of the libraries on each pi. I followed the instructions I wrote at the beginning of the year to set up ssh communications between my tablet and the new pi. I also setup PyCharm to use the version of python on the Pi and run it there. I also installed the serial master library that will allow the Pi to control the Arduino.

## Day Two:

controlled Arduino from Pi.
Figured out how to use limit switch.
Tried to use servo.
Mapped ports.

## Day Three:

Found an existing library.
Installed it.
got stepper working.
Communication not working.
Tried switching out many things.

## Day Four:

Spent day switching out more things.
helped out with the ball wall.

## Day Five:

Used logic analyzer.
Crimped new cables.
Arduino sending and receiving correctly.
Serial communication chip on MIB passing on correct signal to Pi.
Pi not detecting any signal.
