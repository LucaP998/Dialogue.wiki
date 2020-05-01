Here i will explain how to modify the appearence of your dialogue.

IMPORTANT: if you want to change anything about the canvas, open the "Dialogue" prefab, don't change it in the scene!

The first thing you need to do is place the "Dialogue" prefab inside the canvas.
This prefab contains both the manager and the visuals of the dialogue.

![Capture](https://user-images.githubusercontent.com/46990904/80808814-a1a2bc80-8bc0-11ea-819b-2e90a32190db.PNG)

Now let's take a look at each object in the hierarchy:

-Dialogue, this is the main prefab, and it contains the "Dialogue manager" script, to know more about it visit the "Dialogue Manager" section of this wiki.

-View, this contains all the visual aspects of the dialogue, but you don't need to touch this.

-DialoguePiece, this contains all the visuals about the dialogue piece.

-DialogueBackground, this is the image behind the main text, to modify this, drag a new sprite in the "Source Image" field in the image component on the inspector.

![Capture](https://user-images.githubusercontent.com/46990904/80808485-f5f96c80-8bbf-11ea-8289-5a115f8fb0aa.PNG)

-Text(TMP), this is the displayed text of the dialogue, by modifying this you can change how the text of the dialogue looks. For example, it is possible to change font by changing the right values on the inspector.
   
![Capture](https://user-images.githubusercontent.com/46990904/80808688-51c3f580-8bc0-11ea-9246-4abadd9a7aa4.PNG)

-Portrait, this is where the image of the character will be displayed, no need to modify this.

-NameFrame, here, the character name will be displayed, you can assign this an image to have it as a background for the name, or turn off the "Image" component if you don't want it.

-Name, by changing this you can choose how the character's name text will be displayed, it is possible to change various properties, such as font and font size.
 
-ButtonList, the choices' buttons are contained in this object, the number of buttons rappresents the maximum number of choices that you can add to your dialogue. By default the maximum number of choices is 4, as there are 4 buttons. If you want to add more choices, add a button to the button list by right clicking on ButtonList > UI > Button, after this remember to open the dialogue manager in the Dialogue object in the canvas, and in the Button list add a new element and select your newly created button.

-Background, this is an image that covers the scene completly, it's turned off by default, if you want to add a background, add a sprite to the Image component

