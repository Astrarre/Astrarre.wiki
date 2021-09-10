# Astrarre Gui v0
This is Astrarre's GUI API. It exists to assist developers in making GUIs and components for those GUIs. It comes with a rendering abstraction that allows anyone, regardless of background, to create their own components using an intuitive API.

```gradle
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-gui-v1-fabric:<version>'
    // if JiJ
    include('io.github.astrarre:astrarre-access-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-util-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-itemview-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-hash-v0-fabric:<version>')
}
```
**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

## Order
I prioritized what you are likely to use first, the further down you go, the more advanced it gets.

## Dimensions
In Minecraft, the coordinate grid is scaled in such a way that a 320x240 window is always visible in the center of the screen. If the window of the client threatens to clip this area, the coordinate grid is scaled down. This also means that things are not drawn or positioned relative to the resolution of the user's screen, rather they operate on a much lower resolution grid. For example, filling a rectangle or displaying a 16x icon will produce an image of the same size as most slots in vanilla GUIs.

## Opening a Clientside GUI
A client-side GUI is one that does not need to communicate with the server to function, as a result, they're much simpler.
```java
// opens a new GUI on the client
ARootPanel panel = ARootPanel.open(); 

// modify an already open GUI
Screen screen = ...; 
ARootPanel panel = ARootPanel.getPanel(screen);
```

The root panel is the "root" component, it is where you will add all your components to. 
It is absolutely positioned, which means adding a component at 0, 0, will cause it to appear at the top left side of your screen.

If we want to add components to the center of the screen, we can do that easily via an `ACenteringPanel`. `ACenteringPanel` finds the center of the screen, and shifts all components added to it by that amount.

```java
ARootPanel root = ...;
ACenteringPanel panel = new ACenteringPanel(root, 320 /*width of your gui in pixels*/, 240 /*height of your gui in pixels*/);

// creates one of those flat buttons, they kinda look like inverted slots
// it is positioned at the top left corner of this centered panel
panel.add(AButton.icon(Icons.Groups.button(8, 8))); 
```

![img](https://github.com/Astrarre/Astrarre/blob/1.17/wiki/gui_tut_v1_0.png?raw=true)

We can move the button around, rotate it or scale it via the `Transform3d` which is an abstraction over matrix transforms.

```java
ARootPanel root = ...;
ACenteringPanel panel = new ACenteringPanel(root, 320, 240);

// moves the button 10 pixels to the right and down
panel.add(AButton.icon(Icons.Groups.button(8, 8)).with(Transform3d.translate(10, 10, 0))); 
```

Most vanilla GUIs have a darkened background, that can be done via
```java
ARootPanel root = ...;
root.darkBackground(true);
```

And most inventory GUIs have that white background on them, the 3d looking one. In astrarre, it exists as an Icon, which is like a component but it's meant to be static (not react to input or change size). Many of these Icons can be created via `Icon.xxx`, eg. `Icon.color(0xFFAA0000, 8, 8)` makes an icon that is an 8x red square. Many default Icons can be found in `Icons` and Icon groups (for buttons and the like) can be found in `Icons.Groups`.

```java
ARootPanel root = ...;
ACenteringPanel panel = new ACenteringPanel(root, 320, 240);
panel.add(new AIcon(new ContainerBackgroundIcon(320, 240)); // AIcon is a component that displays an Icon you can attach a hover handler for tooltips to it.
```

## Opening a Serverside GUI
Serverside GUIs are GUIs that have a serverside component, aka, they require data from the server to display on the client.
```java
// sends a packet to the server to tell it to open a screen handler, the server then sends a packet back to the client telling it to open the GUI
// I recognize this is somewhat circular, and I will fix it soonish
ServerPanel.openHandled(player, (comms, ARootPanel clientPanel) -> {
	// create the GUI on the client, buttons, slots, etc.
}, (comms, serverPanel) -> {
        // send data to the client, add server side listeners
});
```

The primary use-case of serverside GUIs is for slots for inventories.
```java
Inventory inventory = ...; // the inventory of your block or item or whatever.

// for custom slot behavior (eg. crafting slots) you can extend SlotKey
List<SlotKey> keys = SlotKey.player(player, 0), inv = SlotKey.inv(inventory, 1);

// we link pre here because the hotbar slots and main inventory slots are already linked for us, so we must link our inventory with a higher priority.
keys.forEach(k -> k.linkAllPre(inv)); 
inv.forEach(k -> k.linkAll(keys));
// you also want to be able to shift click from the player inventory to your custom inventory, so u must link them

ServerPanel.openHandled(player, (comms, ARootPanel root) -> {
	root.darkBackground(true);
	ACenteringPanel panel = new ACenteringPanel(root, 320, 240);
	panel.add(new AIcon(new ContainerBackgroundIcon(320, 240)); 

        // grids and lists auto-align components inside of them, they're quite handy
        AList playerInv = new AList(Axis2d.Y);
	AGrid mainInventory = new AGrid(18, 9, 3); // 9x3 grid of 18x slots
	for(int row = 0; row < 3; row++) {
		for(int column = 0; column < 9; column++) {
			int index = 9 + (row * 9) + column;
			mainInventory.add(new ASlot(communication, panel, player.get(index));
		}
	}

	AList hotbar = new AList(Axis2d.X);
	for(int i = 0; i < 9; i++) {
		hotbar.add(new ASlot(communication, panel, player.get(i)));
	}
	
	playerInv.add(grid);
	// add a bit of space between the hotbar and main like vanilla player inventories
	playerInv.add(hotbar.with(Transform3d.translate(0, 4, 0)));

	panel.add(playerInv.with(Transform3d.translate(144, 100, 0));

        // TODO: construct the clientside display for your inventory, left as an exercise for the reader
}, (comms, serverPanel) -> {
        inv.forEach(k -> k.sync(communication, panel));
        keys.forEach(k -> k.sync(communication, panel));
});
```

## Components
Now that you understand how to open a GUI and add components to it, let's go over all of the included components.

### AHoverableComponent
A component that has configurable behavior for when the user hovers over it.
```java
AHoverableComponent component = ...;

component.onHover.andThen((c, r) -> {...});

// makes the component display a minecraft-style tooltip
component.tooltipDirect(builder -> builder.text("hello!", true));
```

### AToggleableComponent
A component that can be enabled/disabled, depending on the component this can mean different things.

### ASlot extends AHoverableComponent implements AToggleableComponent
Most of the relevant information was already discussed in the serverside gui tutorial.

Disabling the component prevents it from being used ON THE CLIENT, IF YOU WANT TO DISABLE IT PROPERLY, YOU MUST DISABLE IT FROM THE SERVER!!! 
This can be done via a custom implementation of SlotKey, or by enforcing it in your Inventory class.

In some cases you don't really care if the client can bypass this lock, it may be just there for user experience, so this is a useful utility.

### AButton extends AHoverableComponent implements AToggleableComponent
It's a button, not much more needs to be said.
```java
AButton button = AButton.icon(Icons.Groups.INFO); // creates a button based on an icon group
button.onClick(c -> {...});
```

### ACenteringPanel
Most of the relevant information was already discussed in the clientside gui tutorial.

### AClippedPanel
A panel that cuts off anything that's rendered outside its bounds

### AGrid
Aligns components added to it into a grid space

### AScrollBar
```java
AScrollBar bar = ...;
// old and new are floats that range from 0-1 depending on the position of the scrollbar
bar.onChange.andThen((old, new) -> {...});
panel.add(bar.withButtons()); // creates a new APanel with the scroll bar and up and down buttons
```

## Networking
PacketHandler is the class you use for networking. Packets are identified via a hash, this is done to avoid needing registration, which I hate.
To send a packet to the client, make a subclass of the `PacketKey` class with an id and any extra data that may help distinguish your key from others of the same type. For an example, u can see `SlotKey`.

## Custom Components
soon:tm:
```java
public class MyComponent extends AComponent {


}
```