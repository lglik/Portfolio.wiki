### 10/24/18 - 10/30/18
## Day One:
Today, I worked more on the code for making the electromagnets change state slower. I spent a large amount of time trying to troubleshoot why the code was not working. Eventually, I realized the problem was that I was using a variable to store the previous state of the magnets. There are thirty-three magnets, so when I ran the code, only the first magnet would change state, because when the other magnets tried to change state, it thought that they were already at the desired state, so the PWM value was not changed. I replaced the variable with an array with each magnet at its own index and the code worked perfectly. I then began work on how to actually make them change state slower. I wrote some code that increments or decrements the PWM values extremely slowly. There were no errors, but the GUI would freeze when I tried to press a button to change the state of the magnets.

## Day Two:
absent

## Day Three:


## Day Four:



## Day Five:

