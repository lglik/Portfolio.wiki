### 01/14/19 - 01/18/19
## Day One:

I kept looking for a way to make i2cget return more than one byte since it seemed unlikely to me that there would not be a way to do that. From looking through the documentation online, I found out that the function could be set to return a word which would return both bytes in this case. Strangely, the parameter w that sets it into "word mode" is simply added at the end of the command in termit and not with the standard "-[parameter]" format. I successfully got both bytes from the register and used that information to determine that the board was in "single shot" mode. This was what I had expected since this was the default mode according to the documentation. I opened up the library for the board and took a look at the code. I first went about trying to understand how the parameters I would pass in my code were manipulated and then passed to the board. First, the channel number passed as a parameter was converted into a byte, then a second empty byte was append to it. Using bitwise "|=" operations, the gain, mode, and data rate were all added as bits to the word. Then, the bytes were split apart and individually sent to registers on the board.

## Day Two:
changed parameters
tried to write to registers directly
kinda semi-worked
would not work for project

![Image 1](https://raw.github.com/lglik/Portfolio/master/images/_ReadCode.PNG)

The _read function in the ADS1015 library.

## Day Three:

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

Absent.
