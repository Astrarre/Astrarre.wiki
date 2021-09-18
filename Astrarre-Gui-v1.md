# Astrarre Gui v1
This is Astrarre's GUI API. It exists to assist developers in making GUIs and components for those GUIs. It comes with a rendering abstraction that allows anyone, regardless of background, to create their own components using an intuitive API.

**[Examples](https://github.com/Astrarre/Astrarre/blob/91a30e7ac14311da14e2e9e0373582dee3e335bf/astrarre-gui-v1/src/testmod/java/insane_crafting/InsaneCraftingTable.java#L76)**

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
// ACenteringPanel finds the bounds of all it's components and centers itself based on that.
// Since there is only one button in this gui, the button will be moved to the center of the screen

ACenteringPanel panel = new ACenteringPanel(root);
panel.add(AButton.icon(Icons.Groups.button(8, 8))); 
```

![img](https://github.com/Astrarre/Astrarre/blob/1.17/wiki/gui_tut_v1_0.png?raw=true)

We can move the button around, rotate it or scale it via the `Transform3d` which is an abstraction over matrix transforms.

```java
ARootPanel root = ...;
ACenteringPanel panel = new ACenteringPanel(root);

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
ACenteringPanel panel = new ACenteringPanel(root);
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
	ACenteringPanel panel = new ACenteringPanel(root);
	panel.add(new AIcon(new ContainerBackgroundIcon(320, 240)); 

        // this is primarily an example to show you how the API works, there's a utility method that does this for you (ASlot#playerInv)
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
```java
AButton button = new AButton(Icons.Groups.INFO, c -> {...}); // creates a button based on an icon group

// adds another button state, with 2 states it's like a toggleable button
button.addState(Icon.Groups.X, c -> {...});

// though u can always just do this
AButton button = AButton.toggle(Icons.Groups.INFO, Icons.Groups.X, (cursor, state) -> {...});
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
Astrarre's Component API comes with astrarre-rendering-v1 which adds a nice rendering abstraction to the game

## Rendering
```java
import io.github.astrarre.gui.v1.api.component.AComponent;
import io.github.astrarre.gui.v1.api.listener.cursor.Cursor;
import io.github.astrarre.rendering.v1.api.space.Render3d;
import io.github.astrarre.rendering.v1.api.space.item.ModelTransformType;
import io.github.astrarre.rendering.v1.api.util.AngleFormat;

import net.minecraft.item.ItemStack;
import net.minecraft.item.Items;

public class TestCustomComponent extends AComponent {
	public TestCustomComponent() {
		this.setBounds(100, 100); // bounds are used by mouse listeners and aligners like AList
		this.lockBounds(true); // this locks the bounds, you can unlock it, but no one else can (the method is protected)
	}

	@Override
	protected void render0(Cursor cursor, Render3d render) {
		render.fill().rect(0xff00ff00, 0, 0, 100, 100);

		// renders a glow item frame 16x16 pixels
		render.item().render(ModelTransformType.Standard.GUI, new ItemStack(Items.GLOW_ITEM_FRAME));

		// renders a line from 0, 0 to 100, 100
		render.line(0xff00ff00, 0, 0, 100, 100);

		// rotates the renderer 90 degrees about 0, 0, all rendering within the try-with-resources will be transformed
		try(var ignore = render.rotate(AngleFormat.DEGREES, 90)) {
			// translates the renderer 10 pixels down and to the right
			try(var ignore1 = render.translate(10, 10)) {
				render.text(true).render("hello!"); // renders "hello!" as text with the minecraft shadow text
			}
		}

		try(var ignore = render.scale(2, 2)) {
			render.text(false).render("bru");
		}
	}

	/**
	 * If your component's bounds is not rectangle, you can override this method to filter mouse events or {@link #onMouseEnter(Cursor, Render3d)}/{@link #onMouseExit(Cursor, Render3d)}
	 */
	@Override
	public boolean inBounds(float x, float y) {
		return super.inBounds(x, y);
	}

	@Override
	protected void onMouseEnter(Cursor cursor, Render3d render) {
		// a mouse listener not required for this, this is handled by AComponent
		// this event is fired when the cursor enters the component
	}

	@Override
	protected void onMouseExit(Cursor cursor, Render3d render) {
		// same goes for this

		// this.pre and this.post are utility classes that allow you to "store" bits of rendering code
		// for example this will be executed after render0 for the next 500 milliseconds after the user's cursor leaves
		// the component
		this.post.putTimed("test", (c, r) -> {
			r.fill().rect(0xaaff0000, 0, 0, 100, 100);
		}, 500);
	}
}
```


## MouseListener
Components can listen to mouse events (eg. when the client clicks on the component)
