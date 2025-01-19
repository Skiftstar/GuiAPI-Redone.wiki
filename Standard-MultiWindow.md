A MultiWindow is able to store Windows and change between them via pagination.

For stuff like [preventClose](https://skiftstar.github.io/GuiAPI-Redone/Kyu/GuiAPI_Redone/Window/Openable.html#isPreventClose()) always the Window currently opened is considered in the listeners.

Let's create a new MultiWindow
```
public class MyMultiWindow extends MultiWindow {

    public MultiWindowTest(GUI gui, Player player) {
        super(gui, new PaginationBar());

        
    }
}
```

now let's add the SimpleWindow we created [here](https://github.com/Skiftstar/GuiAPI-Redone/wiki/Simple-Chest-Window). You have to add atleast 1 window before opening the MultiWindow, otherwise an exception will be thrown (see all exceptions [here](https://skiftstar.github.io/GuiAPI-Redone/Kyu/GuiAPI_Redone/Exceptions/package-summary.html)
```
public class MyMultiWindow extends MultiWindow {

    public MyMultiWindow (GUI gui, Player player) {
        super(gui, new PaginationBar());

        addWindows();
    }

    private void addWindows() {
        SimpleWindow window = new SimpleWindow(getGui(), 6, "title");

        addWindow(window);
    }
}
```

How about we add an item to our first SimpleWindow that lets us add more Windows as we please?
```
    private void addWindows() {
        SimpleWindow window = new SimpleWindow(getGui(), 6, "title");
        addWindow(window);

        //Item to add a Page
        GuiItem addPageItem = new GuiItem(Material.DIAMOND, "New Page", 1)
            .withListener(e -> {
                SimpleWindow newWindow = new SimpleWindow(getGui(), 6, "title");
                addWindow(newWindow);
            });

        window.addItem(addPageItem);
    }
```

Let's also customize the PaginationBar a bit
```
getPaginationBar().setToolbarItems(Material.WHITE_STAINED_GLASS_PANE, Material.OAK_SIGN);
```

Just open it like any other Window
```
MyMultiWindow window = new MyMultiWindow(gui, player);
gui.openWindow(window);
```