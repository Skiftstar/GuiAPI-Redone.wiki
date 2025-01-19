First you'll want to create your Window class, which extends `ChestWindow` and calls the super constructor with the parameters
```
public class SimpleWindow extends ChestWindow {

    public SimpleWindow(GUI gui, int rows, String title) {
        super(gui, rows, title);
    }
    
}
```

Simply said, this all you'd need to do, you would now be able to open the Window like so:
```
GUI gui = new GUI(player, plugin);
SimpleWindow window = new SimpleWindow(gui, 6, "title");
gui.openWindow(window);
```

Let's add some stuff to our Window tho !
Say we want to add an item that says "Hello World!" to our player on click:
```
public class SimpleWindow extends ChestWindow {

    public SimpleWindow(GUI gui, int rows, String title) {
        super(gui, rows, title);

        addItems();
    }

    private void addItems() {
        GuiItem item = new GuiItem(Material.PAPER, "Name", 1).withListener(e -> {
            getGui().getHolder().sendMessage(Component.text("Hello World!"));
        });

        setItem(item, 0);
    }
    
}
```

Let's also add another item that changes its own name when we click on it
```
GuiItem nameChanger = new GuiItem(new ItemStack(Material.BOOK));
nameChanger.withListener(e -> {
   nameChanger.setName("new Name");
});

addItem(nameChanger);
```

Let's also change our window so that we print out something when the player closes the window
```
    public SimpleWindow(GUI gui, int rows, String title) {
        super(gui, rows, title);

        addItems();
        setOnClose(e -> {

            getGui().getHolder().sendMessage(Component.text("Goodbye!"));

            gui.unregisterListener(); //Has to be called manually, since setOnClose disables the automatic unregistering
        });
    }
```