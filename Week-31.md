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


## Day Four:



![Image 2](https://raw.github.com/lglik/Portfolio/master/images/IMG_.jpg)


## Day Five:

