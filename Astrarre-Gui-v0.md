## Astrarre Gui v0
This is Astrarre's Gui API. It allows you to make serverside GUIs that are synced to the client, or completely clientside GUIs. It is paired with Astrarre's Rendering API to provide a simple and intuitive API interface for modders to use. This means you can write new guis easily with little to no understanding of rendering!

### Client Synced Drawables
Astrarre's ScreenHandler analog are client-synced drawables, these are registered in `DrawableRegistry`. You create them on the server, then they are serialized by ID to the client. The reason why we don't use the vanilla approach of just hoping the IDs happen to line up because the code is identical on both sides was abandoned because I felt it was too hacky, and because you need the server to tell the client to open the gui anyways, latency wasn't a concern here.

Opening a screen
---
For this tutorial we're going to make a very basic screen and add on to it as we go.\
First let's create a method for our gui
```java
import io.github.astrarre.gui.v0.api.RootContainer;
import io.github.astrarre.networking.v0.api.network.NetworkMember;
import net.minecraft.server.network.ServerPlayerEntity;
public class TestModGui {
        // to open our gui, we simply call this method and the gui will be sent to the client
	public static void open(ServerPlayerEntity entity) {
		RootContainer.open((NetworkMember) entity, container -> open(entity, container));
	}
	
	protected static void open(ServerPlayerEntity entity, RootContainer container) {
		// here's where our gui will be created
	}
}
```

Make sure to take a look at the methods in `RootContainer`\
Notice how in vanilla GUIs, the background goes dark and there is a big gray rectangle in which all the pictures, slots, and components are put into. To start, let's replicate just that part\
![anvil sample](https://static.wikia.nocookie.net/minecraft_gamepedia/images/a/a2/Anvil4.png/revision/latest/scale-to-width-down/250?cb=20200527152735)

```java
protected static void open(ServerPlayerEntity entity, RootContainer container) {
	// the content panel is the panel of the entire screen. It's origin is at [0, 0] (the top left of the screen)
	Panel contentPanel = container.getContentPanel();
	// to emulate minecraft guis, we want to make the background go dark-ish
	contentPanel.add(new DarkenedBackground(container));
	// we want our gui to be in the middle of the screen, so
	// This object will re-translate itself every time the screen resizes such that the center of the panel is aligned with the center of the screen
	CenteringPanel center = new CenteringPanel(container, 175, 165);
	contentPanel.add(center);
	// here, we create a beveled rectangle. 'Bevel' is an outline, this component is basically just a grey rectangle with a special border 
	// (this is the same one minecraft guis use)
	// we use the shortcut constructor to tell the beveled rectangle to fill up the entire centering panel
	center.add(new BeveledRectangle(container, center));
}
```

Now let's open our GUI
```java
public class TestItem extends Item {
	public TestItem(Settings settings) {
		super(settings);
	}

	@Override
	@Environment (EnvType.CLIENT)
	public ActionResult useOnBlock(ItemUsageContext context) {
		PlayerEntity entity = context.getPlayer();
		if (!context.getWorld().isClient && entity != null) {
			TestModGui.open((ServerPlayerEntity) entity);
		}
		return ActionResult.CONSUME;
	}
}
```
Opening it should create a GUI that looks something like this\
![result](https://github.com/Astrarre/Astrarre/blob/main/wiki/gui_tut_0.png?raw=true)

Making your own drawable
---
I will take you through a step by step process of making your very own `Drawable`