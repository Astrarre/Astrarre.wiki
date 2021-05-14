## Astrarre Gui v0
This is Astrarre's Gui API. It allows you to make serverside GUIs that are synced to the client, or completely clientside GUIs. It is paired with Astrarre's Rendering API to provide a simple and intuitive API interface for modders to use. This means you can write new GUIs easily with little to no understanding of rendering
```gradle
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    // the latest version of each module can be found on the main readme for this project
    modImplementation 'io.github.astrarre:astrarre-gui-v0-fabric:<version>' // includes needed fapi modules
    //modImplementation 'io.github.astrarre:astrarre-gui-v0-fabric-lite:<version>' does not
}
```

**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

### Client Synced Drawables
Astrarre's ScreenHandler analog are client-synced Drawables, these are registered in `DrawableRegistry`. You create them on the server, which can then be serialized by ID to the client. The reason why we don't use the vanilla approach of just hoping the IDs happen to line up because the code is identical on both sides was that I felt it was too hacky, and because you need the server to tell the client to open the GUI anyways, latency wasn't a concern here.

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
		RootContainer.openC((NetworkMember) entity, container -> open(entity, container));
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
	APanel contentPanel = container.getContentPanel();
	// to emulate minecraft guis, we want to make the background go dark-ish
	contentPanel.add(new ADarkenedBackground());
	// we want our gui to be in the middle of the screen, so
	// This object will re-translate itself every time the screen resizes such that the center of the panel is aligned with the center of the screen
	ACenteringPanel center = new ACenteringPanel(175, 165);
	contentPanel.add(center);
	// here, we create a beveled rectangle. 'Bevel' is an outline, this component is basically just a grey rectangle with a special border 
	// (this is the same one minecraft guis use)
	// we use the shortcut constructor to tell the beveled rectangle to fill up the entire centering panel
	center.add(new ABeveledRectangle(center));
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

### Adding Inventory Slots
Well that's neat, ain't it? We're missing slots though, so let's add those
```java
...

List<ASlot> hotbar = new ArrayList<>();
for(int inventoryRow = 0; inventoryRow < 3; ++inventoryRow) {
	for(int inventoryColumn = 0; inventoryColumn < 9; ++inventoryColumn) {
		ASlot slot = new APlayerSlot(entity.inventory, inventoryColumn + inventoryRow * 9 + 9);
		slot.setTransformation(Transformation.translate(6 + inventoryColumn * 18, 82 + inventoryRow * 18, 0));
		center.add(slot);
		hotbar.add(slot);
	}
}

for(int hotbarIndex = 0; hotbarIndex < 9; ++hotbarIndex) {
	ASlot slot = new APlayerSlot(entity.inventory, hotbarIndex);
	slot.setTransformation(Transformation.translate(6 + hotbarIndex * 18, 140, 0));
	center.add(slot);
	slot.linkAll(container, hotbar);
	for (ASlot hotbarSlot : hotbar) {
		hotbarSlot.link(container, slot);
	}
}
```
![result](https://github.com/Astrarre/Astrarre/blob/main/wiki/gui_tut_1.png?raw=true)

Easy right? This can also all be done for you via `ContainerGUI`, if using with REI, take a look at the [Test Mod](https://github.com/Astrarre/Astrarre/blob/main/src/testmod/java/io/github/astrarre/testmod/TestModREIPlugin.java)

There are other Drawables in the API, but now it's time to learn how to make your own.

Making your own drawable
---
I will take you through a step by step process of making your very own `Drawable`\
**Remember, if you extend another drawable class, you MUST use the constructor that takes a DrawableRegistry.Entry parameter**\
(if there are none, I probably forgot to add it, open a bug report)\
We start with this
```java
import io.github.astrarre.gui.v0.api.Drawable;
import io.github.astrarre.gui.v0.api.DrawableRegistry;
import io.github.astrarre.gui.v0.api.RootContainer;
import io.github.astrarre.networking.v0.api.io.Input;
import io.github.astrarre.networking.v0.api.io.Output;
import io.github.astrarre.rendering.v0.api.Graphics3d;
import io.github.astrarre.util.v0.api.Id;

public class TestDrawable extends ADrawable {
	private static final DrawableRegistry.Entry ENTRY = DrawableRegistry.register(Id.create("mymod", "drawable"), TestDrawable::new);
	public TestDrawable() {
		super(ENTRY);
		// this is the normal constructor, take params, do whatever
	}

	private TestDrawable(NBTagView input) {
		super(ENTRY);
		// this constructor is only called on the client, and is where you deserialize your component
	}

	@Override
	protected void render0(RootContainer rootContainer, GuiGraphics graphics, float tickDelta) {
		// this is where you render your component
	}

	@Override
	protected void write0(RootContainer rootContainer, NBTagView.Builder output) {
		// this method is called when the component is to be serialized to the client
	}

	/**
	 * this must be called in your mod initializer
	 */
	public static void init() {}
}
```
let's make a simple power meter. For that, we need to know how much power there is
```java
public class TestDrawable extends Drawable {
	private static final DrawableRegistry.Entry ENTRY = DrawableRegistry.register(Id.create("mymod", "drawable"), TestDrawable::new);
	protected int power = 32;

	public TestDrawable() {
		super(ENTRY);
		this.setBounds(Polygon.rectangle(40, 9)); // we set the bounds here for when we want to listen to mouse events
	}

	... // we don't need to set the bounds in our input ctor

	@Override
	protected void render0(RootContainer rootContainer, GuiGraphics graphics, float tickDelta) {
		// this is where you render your component
		// first we draw a background
		graphics.fillRect(40, 9, Graphics3d.getARGB(255, 255,255));
		// then we fill a bar up to whatever our power level is
		graphics.fillGradient(Math.min(this.power, 40), 9, 0xff00ffaa, 0xffaaff00);
	}

...
}
```

It should look something like this
![result](https://github.com/Astrarre/Astrarre/blob/main/wiki/gui_tut_2.png?raw=true)

This is great and all, but we want to be able to set this value from the server. Drawables can communicate with one another by sending packets between the server and client.

```java
import io.github.astrarre.gui.v0.api.Drawable;
import io.github.astrarre.gui.v0.api.DrawableRegistry;
import io.github.astrarre.gui.v0.api.RootContainer;
import io.github.astrarre.networking.v0.api.io.Input;
import io.github.astrarre.networking.v0.api.io.Output;
import io.github.astrarre.rendering.v0.api.Graphics3d;
import io.github.astrarre.rendering.v0.api.util.Polygon;
import io.github.astrarre.util.v0.api.Id;

public class TestDrawable extends Drawable {
	/**
	 * our 'update power level' packet id
	 */
	private static final int UPDATE_POWER = 0;
	
	private static final DrawableRegistry.Entry ENTRY = DrawableRegistry.register(Id.create("mymod", "drawable"), TestDrawable::new);
	protected int power;

	public TestDrawable() {...}

	public TestDrawable(NBTagView input) {
		super(ENTRY);
		this.power = input.getInt("power");
	}

	/**
	 * sets the power and sync's its value to the client, if called on the client, it is ignored
	 */
	public void setPower(int power) {
		if(this.isClient()) {
			this.power = power;
			// this sends the power level to the client
			this.sendToClients(UPDATE_POWER, output -> {
				output.writeInt(power);
			});
		}
	}
	
	@Override // here, we handle the packet, this method is called on the client side
	protected void receiveFromServer(RootContainer container, int channel, NBTagView input) {
		super.receiveFromServer(container, channel, input); // remember to call super!
		if(channel == UPDATE_POWER) {
			this.power = input.getInt("power");
		}
	}

	...

	@Override
	protected void write0(RootContainer rootContainer, NBTagView.Builder output) {
		output.putInt("power", this.power);
	}

	...
}
```

Now, when `setPower` is called on the server, the GUI will update appropriately.\
**Remember, if sending data from the client to the server, you MUST sanitize your inputs!** (the other way around is important too of course)\
The gradient is the wrong way around, but you can draw the power bar vertically and rotate it (more info on the rendering docs)

Our power bar is inaccessible, it's just a blue-green bar, what does it mean? Let's add an info label to it that tells the user what the power bar means when they hover over it.

```java
...

public class TestDrawable extends Drawable implements Interactable {
	// use a translateable text when possible I'm just lazy
	private static final List<Text> TEXT = ImmutableList.of(new LiteralText("The amount of power contained in this item"));

	...

	@Environment(EnvType.CLIENT)
	protected boolean isHover;

	...

	/**
	 * sets the power and sync's its value to the client, if called on the client, it is ignored
	 */
	public void setPower(int power) {
		if(this.isClient()) {
			this.power = power;
			// this sends the power level to the client
			this.sendToClients(UPDATE_POWER, NBTagView.builder().putInt("power", this.power));
		}
	}

	...

	private static final Transformation TRANSLATE = Transformation.translate(7, 0, 0);
	@Override
	protected void render0(RootContainer rootContainer, GuiGraphics graphics, float tickDelta) {
		graphics.drawTexture(AstrarreIcons.INFO);
		try(Close close = graphics.applyTransformation(TRANSLATE)) { // shift the power bar 9 pixels to the right to leave space for the icon
			// this is where you render your component
			// first we draw a background
			graphics.fillRect(40, 7, Graphics3d.getARGB(255, 255, 255));
			// then we fill a bar up to whatever our power level is
			graphics.fillGradient(Math.min(this.power, 40), 7, 0xff00ffaa, 0xffaaff00);
		}

		if(this.isHover) {
			graphics.drawTooltip(TEXT);
			this.isHover = false;
		}
	}

	...

	@Override
	public boolean mouseHover(RootContainer rootContainer, double mouseX, double mouseY) {
		return mouseX <= 9;
	}

	@Override
	public void mouseHover(RootContainer rootContainer, double mouseX, double mouseY) {
		this.isHover = true;
	}

	@Override
	public void onLoseHover(RootContainer rootContainer) {
		this.isHover = false;
	}
...
}
```

Boom
![result](https://github.com/Astrarre/Astrarre/blob/main/wiki/gui_tut_3.png?raw=true)

Those packets are kind of verbose, you can use SyncedProperties with GUI components
```java
public class TestDrawable extends ADrawable implements Interactable {
	...
	public final SyncedProperty<Integer> power = this.createClientSyncedProperty(NBTagType.INTEGER, "power", 0);
	...

	public TestDrawable() {
		super(ENTRY);
		this.setBounds(Polygon.rectangle(47, 7)); // make longer and thinner to align with icon
	}

	...

	@Override
	protected void render0(RootContainer rootContainer, GuiGraphics graphics, float tickDelta) {
		graphics.drawTexture(AstrarreIcons.INFO);
		try (Close close = graphics.applyTransformation(TRANSLATE)) {
			...
			graphics.fillGradient(Math.min(this.power.get(), 40), 7, 0xff00ffaa, 0xffaaff00);
		}

		...
	}

	@Override
	protected void write0(RootContainer rootContainer, NBTagView.Builder output) {}

	...
}
```
