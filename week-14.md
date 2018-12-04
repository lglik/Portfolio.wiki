### 11/28/18 - 12/04/18
## Day One:

When experimenting with changing the battery while the project was running, I quickly realized that if any I2C or GPIO devices are in use when the batteries switch, the project crashes because the temporary loss of power shuts off communication with most of the project. The only time the project is not using any of these devices is when the information scene is active. In this scene some graphics and text are displayed but nothing outside of the Pi is being used. As a temporary solution, I edited the code so that the batteries are checked once when the project starts and whenever the information scene becomes active. This works well enough most of the time but in a museum setting where the project is running for hours and hours its not worth taking the risk that someone would happen to navigate to the information scene every hour or so. I decided to use Python’s built in threading library to create a thread that would check the batteries once an hour. I wrote a thread that constituted of a while True loop that contains an if statement that would constantly be checking the time to see if an hour had passed since the batteries had last been checked.

## Day Two:



## Day Three:



## Day Four:

Absent.

## Day Five:

