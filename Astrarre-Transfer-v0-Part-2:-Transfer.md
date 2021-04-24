# Participant
Participants are basically containers of resources, the analog to `Inventory` is `Participant<ItemKey>`. You can get instances of them through the various accesses in `FabricParticipants`. I would recommend taking a look at the [access api documentation](https://github.com/Astrarre/Astrarre/wiki/Astrarre-Access-v0).

## Transfering
To start let's make an item that adds water to whatever block it's looking at (cauldrons, mod tanks, etc.).

<details>
<summary>Skeleton code</summary>

```java
public class MyItem extends AstrarreTransferTooltippedItem /*just Item works as well*/ {
	public MyItem(Settings settings) {
		super(settings);
	}

	@Override
	public ActionResult useOnBlock(ItemUsageContext context) {
		World world = context.getWorld();
		if (!world.isClient) {
			// code goes here
		}
		return ActionResult.CONSUME;
	}
}
```
</details>

To do this, we first need to get the participant at the block we click on, which can be done like so:
```java
public class MyItem extends AstrarreTransferTooltippedItem /*just Item works as well*/ {
...
	@Override
	public ActionResult useOnBlock(ItemUsageContext context) {
		World world = context.getWorld();
		if (!world.isClient) {
			// this is the block's participant (for the given side)
			Participant<Fluid> participant = FabricParticipants.FLUID_WORLD.get().get(context.getSide(), world, context.getBlockPos());
		}
		return ActionResult.CONSUME;
	}
}
```
Next, we want to insert some amount of water into it. Right now we don't need transaction functionality, so we pass Transaction.GLOBAL as the transaction instance. The returned value is how much water was **actually inserted**. Remember that: It is **NOT THE REMAINDER**!

```java
int inserted = participant.insert(Transaction.GLOBAL, Fluids.WATER, Droplet.BOTTLE);
player.sendMessage(new LiteralText("Inserted " + inserted + "dp"), false);
```

<details>
<summary>Full Code</summary>

```java
public class MyItem extends AstrarreTransferTooltippedItem /*just Item works as well*/ {
	public MyItem(Settings settings) {
		super(settings);
	}

	@Override
	public ActionResult useOnBlock(ItemUsageContext context) {
		World world = context.getWorld();
		if (!world.isClient) {
			Participant<Fluid> participant = FabricParticipants.FLUID_WORLD.get().get(context.getSide(), world, context.getBlockPos());
			int inserted = participant.insert(Transaction.GLOBAL, Fluids.WATER, Droplet.BOTTLE);
			context.getPlayer().sendMessage(new LiteralText("Inserted " + inserted + "dp"), false);
		}
		return ActionResult.CONSUME;
	}
}
```
</details>

The cauldron is the only vanilla block that has a fluid inventory (as of 1.16 when this was written)

![cauldron filling](https://github.com/Astrarre/Astrarre/blob/main/wiki/transfer_tut_1.png?raw=true)

As you can see, we can insert 3 bottles worth of water into the cauldron until it is full, at which point it won't accept any more water. Let's change the code a bit to allow for extracting fluids.

```java
Participant<Fluid> participant = FabricParticipants.FLUID_WORLD.get().get(context.getSide(), world, context.getBlockPos());
if (context.getPlayer().isSneaking()) {
	int extracted = participant.extract(Transaction.GLOBAL, Fluids.WATER, Droplet.BOTTLE);
	context.getPlayer().sendMessage(new LiteralText("Extracted " + extracted + "dp"), false);
} else {
	int inserted = participant.insert(Transaction.GLOBAL, Fluids.WATER, Droplet.BOTTLE);
	context.getPlayer().sendMessage(new LiteralText("Inserted " + inserted + "dp"), false);
}
```

Now, when the player shifts-right-clicks a fluid container, it will extract fluid instead.
![cauldron filling](https://github.com/Astrarre/Astrarre/blob/main/wiki/transfer_tut_2.png?raw=true)

However, let's say it's 1.17 and the lava cauldron has been added, or you're playing with other mods, in this case, we want to extract 1 bottle worth of **any** fluid.

```java
Participant<Fluid> participant = FabricParticipants.FLUID_WORLD.get().get(context.getSide(), world, context.getBlockPos());
if (context.getPlayer().isSneaking()) {
	// a FixedObjectVolume is a container with a fixed size, so this container can hold 1 bottle's worth of fluid
	FixedObjectVolume<Fluid> container = new FixedObjectVolume(Fluids.EMPTY, Droplet.BOTTLE);
	// the participant will try to dump as much of it's contents into our container as possible
	participant.extract(Transaction.GLOBAL, container);
	context.getPlayer().sendMessage(new LiteralText("Extracted " + container.getQuantity(Transaction.GLOBAL) + "dp"), false);
} else {
	int inserted = participant.insert(Transaction.GLOBAL, Fluids.WATER, Droplet.BOTTLE);
	context.getPlayer().sendMessage(new LiteralText("Inserted " + inserted + "dp"), false);
}
```

Ok, that's all nice, but now let's use transactions. Let's say you want to insert 1 bucket and one bucket only, no less, no more. So if there was a container that could store 1/2 bucket of fluid, we would not want to insert anything.

```java
Participant<Fluid> participant = FabricParticipants.FLUID_WORLD.get().get(context.getSide(), world, context.getBlockPos());
try(Transaction transaction = Transaction.create()) { // your 'simulated world'
	int inserted = participant.insert(transaction, Fluids.WATER, Droplet.BUCKET);
	if(inserted != Droplet.BUCKET) {
		transaction.abort(); // read part 1
	} else {
		context.getPlayer().sendMessage(new LiteralText("Inserted " + inserted + "dp"), false);
	}
}
```

Now, when you click on a cauldron that already has a bit of fluid in it, nothing will be inserted, because cauldrons can at most store 1 bucket, but since it already has some, it can't take up a full bucket.



