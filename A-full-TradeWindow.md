The TradeWindow allows you to create a simple way for players to trade items

Make a new Class and extend TradeWindowHolder
```
public class SimpleTradeWindow extends TradeWindowHolder {

    public SimpleTradeWindow(GUI gui, Player partner, String title) {
        super(gui, partner, title);
    }

}
```

and honestly, this is basically all you have to do for that one, feel free to open it like any other window
```
SimpleTradeWindow window = new SimpleTradeWindow(gui, partner, "title");
gui.openWindow(window);
```

Of course there's some customization options here as well, feel free to experiment around!