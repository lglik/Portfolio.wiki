### 04/15/19 - 04/19/19
## Day One:

Today, I worked more on the GUI. First, I worked with Nathan to figure out a good way to have everything reset when a user is finished with their show. This is tricky to do because arrays and attributes in many scenes need to be reset. We discovered that it is possible to reset these from scenes other than those that they are defined in which is lucky. I learned that kivy has methods that will call code when entering or exiting scene. I rewrote a lot of my code to use these new functions which are much cleaner than how a lot of the code was called before. There are a couple of different situations in which the project should reset so I made it that everything is reset whenever the GUI enters the start scene. With this new code I was able to get the timeout code to be fully functional pretty easily by making it go to thew start scene if no touches are detected on the screen after sixty seconds.

## Day Two:

I've been working on getting more feedback from people about my GUI. One comment I've gotten is that the instructions are quite brief and don't really mention anything important. Currently, the instructions explain how pressing the magnetic tree buttons which change their state and pressing the next frame and prev. frame buttons will go to the the next frame and the previous frame. However, it does not mention that the user will be creating a show, nor does it mention what frames are. I added this information in and added some screenshots of a show to more helpfully explain the idea of the project. I also decided to make my project more educational by adding in a slide that explains both electromagnets and electromagnetism in a way that is hopefully easy for small children to understand. I also worked out and fixed some minor bugs I found with the show as well.

![Image 1](https://raw.github.com/lglik/Portfolio/master/images/IMG_9467.jpg)

_The revised instructions screen_

![Image 1](https://raw.github.com/lglik/Portfolio/master/images/IMG_9469.jpg)

_The scene that explains electromagnets_

## Day Three:

I continued to try to improve the GUI by asking people for their feedback on it. I approached students who had never interacted with my project before and asked them to use it. I observed them interact with the GUI and asked them questions about their experience afterward. Mostly. the feedback was positive. However, I did observe and find out a few things. People seemed to struggle to understand that they could swipe the trees on the design scene. I could have added more information in the instructions scene, but I wanted to find a way to communicate the swiping capabilities of the GUI without making the instructions even longer. I decided to use the kivy to have an animation move an icon of a finger across the trees.

## Day Four:

Today I started to work on the Schlieren effect project. This project runs off of an Arduino Mega and an Arduino multi-interface board. My job with this project is to program the Arduino to send PWM signals and receive input from sensors. This project does not have a GUI, so all of the code I will be doing will be back-end coding. I had to spend a lot of time refamiliarizing myself with Arduino's and the Arduino variant of the C programming language. I created a new file for the project and was able to turn on the LED that gets reflected in the mirror. I also was able to send a PWM signal to control both of the fans for the hot and the cold plates. I tried to send a PWM signal to the component that controls the temperature, but I realized that I would need a specific library for the motor controllers.

![Image 2](https://raw.github.com/lglik/Portfolio/master/images/IMG_9472.jpg)

_The Schlieren Effect Project_

## Day Five:

