### 05/31/19
# Final Portfolio Entry

## Magnetic Dancing Trees
### Hardware

The very first hardware change I made was that I added in a new board that connected to the Pi through I2C that would read the voltages of the batteries and pass that information to the Pi. 

I experimented with how to make the magnetic trees more visually appealing and more durable, I tried at over 15 different compositions of ferrous oxide and many different configurations of magnets before swapping out all of the iron filings and magnets and adding in a new acrylic plate under the trees.

Later, I designed an entirely new layout for the batteries and all of the relays. With the old setup, only one of the two banks on the charger would be used and two batteries would charge off of the one bank while the other two powered the project. I completely redid all the wiring for the batteries and the relay and replaced or modified every single wire on that half of the project. In the end, I also switched out the batteries since the old ones had been fried in the previous year.

### Software
I first wrote code that would allow me to read the voltages of the batteries and then switch which batteries were being used automatically. I completely rewrote the code for how the electromagnets are controlled to be able to send them PWM signals to have them move to any position I wanted them to be at. This was to prevent the electromagnets from changing state too fast and flinging the filings away from themselves. I squashed numerous pre-existing bugs I found in the GUI. I also simplified the GUI while retaining all of its functionality. I added more detailed instructions and a mini-lesson about electromagnets to the GUI. Before, for each frame, the 33 trees could only be toggled by tapping on each of them individually. I was able to make it so that you could swipe to change the trees and could even use multiple fingers at once to do so. I changed the starting show to be more power efficient 

## Schlieren Effect


## Rube Goldberg Gumball Vending Machine

rgae