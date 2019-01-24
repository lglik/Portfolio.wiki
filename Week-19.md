### 01/14/19 - 01/18/19
## Day One:

I kept looking for a way to make i2cget return more than one byte since it seemed unlikely to me that there would not be a way to do that. From looking through the documentation online, I found out that the function could be set to return a word which would return both bytes in this case. Strangely, the parameter w that sets it into "word mode" is simply added at the end of the command in termit and not with the standard "-[parameter]" format. I successfully got both bytes from the register and used that information to determine that the board was in "single shot" mode. This was what I had expected since this was the default mode according to the documentation. I opened up the library for the board and took a look at the code. I first went about trying to understand how the parameters I would pass in my code were manipulated and then passed to the board. First, the channel number passed as a parameter was converted into a byte, then a second empty byte was append to it. Using bitwise "|=" operations, the gain, mode, and data rate were all added as bits to the word. Then, the bytes were split apart and individually sent to registers on the board.

## Day Two:

Pictured below is the _read function which is in the library of the ADS1015 and contained the bit-wise operations discussed in the previous portfolio entry. The function I called in the code I wrote is not this function but a different one that only has one line which calls the _read function. However, I discovered that one line had a hard-coded parameter that set the mode to be single-shot. For testing purposes it seemed useful to me to try to be able to modify the registers from the command line and manually set the mode to be continuous. I typed out what I would want the bytes to be and then converted them to hex. I used i2cwrite and the same protocols with the pointer register to write that hex number to the register. To see if this worked I again used i2cget to return the register. I was semi-successful. The bit I had wanted to change was changed correctly, but another bit was also changed. I have absolutely no idea why this happened because the default value for that bit was the same as the value in the bit I put in the new register. I tried to change it again to what I wanted and tried changing some other things, but for some reason that bit would just keep changing. This was quite an issue since that bit would change the datarate to something that would not work with my program. 

![Image 1](https://raw.github.com/lglik/Portfolio/master/images/_ReadCode.PNG)

The _read function in the ADS1015 library.

## Day Three:

would not work for project
realized which file was correct one
made changes
numbers worked
logic statements
ran test
semi-worked
changed numbers
charged overnight

## Day Four:
came in early to start test
lasted 2 hours or so
can change wiring to charge faster
can write timeout code

![Image 2](https://raw.github.com/lglik/Portfolio/master/images/battControl.PNG)

## Day Five:

Absent. 🧐😔🤠
