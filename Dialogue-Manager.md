NOTE: read this if you want to change keys, or if you want to know more about the dialogue manager, otherwise you can skip this section of the wiki.

The dialogue manager is a prefab containing various options about the dialogue, it also contains the graphic aspect of this dialogue system. This is the main part of this dialogue system, if you want dialogues in your game, put this prefab inside the canvas in your scene.

![Capture](https://user-images.githubusercontent.com/46990904/80806911-23dcb200-8bbc-11ea-924f-a32c5caf7cb0.PNG)

There are a lot of fields in this one, i will now explain them individually, but don't worry, you probably won't need to touch any of these, as they are all already filled:

-Buttons, these are the buttons for the choices, the number of buttons is the maximum number of choices possible during a dialogue. By default, the maximum number is 4, if you want to increase this add a button both to the "button list" object in the hierarchy and to this list by pressing the "+" button in the top right and dragging the newly added button from the hierarchy to the inspector.
NOTE: before modyfing the canvas, look at the canvas section of this wiki.

-Portrait, the character's image will be displayed here.

-Background view, this is an optional background that you can add if you want, but the background is off by default, if you want to add a background look at the canvas section of the wiki.

-Text Background, this is the image behind the text.

-Actor Name, the actor's name will be displayed here.

-Dialogue Text, the speech will be displayed here.

Dialogue Object, the graphic part of the dialogue.

Letter Sound Source/Generic Sound Source, these are the audio sources for the different types of sound.

![Capture](https://user-images.githubusercontent.com/46990904/80807826-71f2b500-8bbe-11ea-8ca7-0bf4626fa3f4.PNG)

These two fields are probably the only ones you should change. The confirm button is used to advance in the dialogue after it appeared in its entirity on screen.
The Skip button is used to skip the type out process and make the dialogue display instantly, it can also be used to advance.
To change the buttons click on the drop-down menu and choose a new button.

