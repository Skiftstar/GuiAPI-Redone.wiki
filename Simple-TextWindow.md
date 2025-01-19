A TextWindow requires [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) keep this in mind!

TextWindows are perfect for getting input from the user, and they're really simple to use!
Once again, create a new Class for your TextWindow
```
public class SimpleTextWindow extends TextWindow {

    public SimpleTextWindow(GUI gui) {
        super(gui);
    }

}
```

Let's add some inital Lines that will be displayed once the window is opened
```
    public SimpleTextWindow(GUI gui) {
        super(gui);

        //Initial Lines displayed when the sign opens
        setInitalLines("Line 1", "", "Line 3", "Line 4");
    }
```

and let's add a function that will be called once we press the 'submit' button
```
    public SimpleTextWindow(GUI gui) {
        super(gui);

        //Initial Lines displayed when the sign opens
        setInitalLines("Line 1", "", "Line 3", "Line 4");

        //Function that gets executed when the user submits input
        //lines is a List<String> with Size 4
        setOnSubmit(lines -> {
            Bukkit.broadcastMessage(lines.get(0));   
        });
    }
```

You can once again just open the Window like any other
```
SimpleTextWindow window = new SimpleTextWindow(gui);
gui.openWindow(window);
```