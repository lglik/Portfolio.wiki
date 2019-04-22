### 04/08/19 - 04/12/19
## Day One:

Today, I continued to work on the simple GUI. I finished copying over the array of magnetic tree buttons which took quite some time. I added in a button to go between the simple GUI and the advanced GUI. I made the project go to the simple GUI first since I reasoned that it would make more sense to have someone decide to do something more advanced than to not understand a complicated GUI. I added in four mock buttons for preset shows. I did not actually program any shows but just created the buttons so that I would have a screen that would work as a proof of concept. Once this was done, I decided to show my idea to Mr. Shaer. He agreed that my simple GUI would be much easier to use and would create a more visually pleasing effect. However, he said that it was more important to prioritize the level to which the user can interact with the project. He said that the only thing he wanted a user to be able to do with the project to be designing their own show. He directed me to not have a simple GUI but instead work on streamlining and improving the more complicated GUI.

![Image 1](https://raw.github.com/lglik/Portfolio/master/images/IMG_9439.jpg)

_The mock buttons on the simple GUI screen_

## Day Two:

I changed the default screen to be the more complicated GUI and removed the simple GUI button. I then started to plan on how to completely overhaul the GUI for the design scene. I displayed the GUI on the monitor and then used a dry-erase marker to map out the changes I wanted to make. I decided to remove the All On and All In buttons, because, while they are useful, I could remove them without actually losing any functionality. I also removed the randomize button since a random scene could be made quite easily by a user if they just move their finger randomly around the screen. I had never really understood the purpose of the save button since a user would always want to save their design, and if they didn't they could use the delete button. Therefore, I bound the functions associated with the save button, to the next frame, previous frame, and play show buttons. I also removed the reload frame button which as far as I can tell, did not do anything.

worked to fix mirroring and decrementing issue

## Day Three:

Worked to reformat/condense code and make it more efficient.

## Day Four:

condensed/reformed code more


![Image 2](https://raw.github.com/lglik/Portfolio/master/images/IMG_.jpg)



## Day Five:

I created a new screen class called timeout that had a on_touch method that would reset the variable that stores the time since the last touch. If the value stored in this variable exceeds a preset value, other code could be triggered. For now, I was not sure what the timeout code would do when triggered so I just made it set the current scene to be the start scene. To make it so that this timeout class is active on every screen, I made each screen extend the timeout screen.

made saving frames and many frame things work
added timeout code