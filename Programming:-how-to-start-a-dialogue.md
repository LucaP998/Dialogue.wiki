NOTE:This is a little section for programmers, explaining how to make an in game class start a dialogue. But anyone is welcomed to read this if interested.

The Dialogue manager uses the Singleton pattern.

![Capture](https://user-images.githubusercontent.com/46990904/80811921-390b0e00-8bc7-11ea-84c4-903c4a9151d3.PNG)

The example above shows how to get the manager's reference, and by calling the StartDialogue method, you can pass the Dialogue you want to start.

The dialogue manager has various events, if you want to know when the dialogue is over, you can add a method to the DialogueEnd event, this way you can block your character movement until the dialogue is over.

You can also do specific actions depending on the choices, to do this add a method to the ChoiceMade event. This event will return the choice's name string.





