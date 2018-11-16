### 11/14/18 - 11/27/18
## Day One:

Absent.

## Day Two:

Today, I was able to successfully change the direction of the current going through the magnets. Using this, I wrote some code as a proof of concept that would slowly move the trees out, off, in, off, out, off, in, in a loop. I was also able to easily change the speed at which it does so which will be very useful in the future. I have started to write methods that will make the magnets move to a certain state, and will use if statements to make it so the current state of the magnet does not need to be specified. I also worked with Ken on the board that reads current from the batteries. One of the issues is that the board was not attached via the default port so the example code was not working. We then received actual values from the boards which was great, but they were not reflective of the actual state of the batteries. We believe that the issue lies in parts of the board and one of the pairs of batteries, not being grounded.

## Day Three:

I continued to work on writing code to ramp the PWM values of the magnets. I had already made it so that I could tell the magnets to move between certain predetermined states, where I was hard coding what PWM values it should go to. today, I wrote code that calculates how fast and between which the values the PWM should change in order to change to a specified state. I also made a lot of my code into methods to make the code easier to understand and shorter. I made functions for switching direction, setting speed and turning all of the magnets, not just one at a time, to a certain state. It was really great to finally have all of this working after so many weeks. The next step is to actually move over and implement this code into the main.py file for the project.

### No School until 11/26

## Day Four:


## Day Five:

