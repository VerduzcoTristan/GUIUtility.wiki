## So you want to open your GUI...
_Umm... Of course I want to open my GUI that's literally the whole reason I'm doing this. Stop wasting my time._

Ok then, lets open your GUI. To open your GUI, you need to use that [GUIManager](https://github.com/VerduzcoTristan/GUIUtility/blob/main/com/devmclovin/gui/GUIManager.java) that you put in your main class [earlier](https://github.com/VerduzcoTristan/GUIUtility/wiki/developer-introduction#getting-started). You can use the #open() method to open your GUI by passing in a player and an instance of the GUI you want to use. (Multiple player support soon)

Here is an example: 

    //myGui is a child of the GUI class
    YourIncredibleGUI myGui = new MyIncredibleGUI(super, secret, stuff, here, man);
    YourMainClassInstance.getGui().open(player, myGui);

Congrats, you're done! You made a fully functioning GUI!