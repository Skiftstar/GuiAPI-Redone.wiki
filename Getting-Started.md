First you'll want to create a GUI object like so:
```
//Player being your player that will be shown the Windows to
//Plugin being a reference to your Main Class
GUI gui = new GUI(player, plugin);
```

Then you'll want to create a Window of your choice. Since all Windows are abstract you'll have to make your own class and extend the window you want.
```
public class SimpleWindow extends ChestWindow {

    public SimpleWindow(GUI gui, int rows, String title) {
        super(gui, rows, title);
    }
    
}
```

Which you can then create a new instance of and open via the gui object
```
SimpleWindow window = new SimpleWindow(gui, 6, "title");
gui.openWindow(window);
```

The API will automatically handle the Inventory Listeners and unregister them once no more windows are open (unless otherwise stated in the documentation! Some changeable options for the windows disable the automatic unregistering since you wouldn't want the API to unregister your listener when you're still using the windows)

For Examples of some windows, check the sidebar and don't forget the [JavaDoc](https://skiftstar.github.io/GuiAPI-Redone/)
All preexisting Window Types can be found in the Window.WindowImpl Package (see [here](https://skiftstar.github.io/GuiAPI-Redone/Kyu/GuiAPI_Redone/Window/WindowImpl/package-summary.html))