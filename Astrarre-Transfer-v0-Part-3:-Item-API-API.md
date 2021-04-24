[I recommend you first read the Access API documentation](https://github.com/Astrarre/Astrarre/wiki/Astrarre-Access-v0).

Let's make an infinite fluid cell, an item that can be filled with any amount of a single fluid. First, we want to tell Astrarre that our item implements the fluid API, so we implement the `ItemProvider` interface and make sure the `FLUID_ITEM` access is the one accessing us.
```java
public static class FluidCellItem extends Item implements ItemProvider {
	public FluidCellItem() {
		super(new Settings().maxCount(1)); // stack size 1 for simplicities sake
	}

	@Override
	public @Nullable Object get(Access<?> access, Direction direction, ItemKey key, int count, Object container) {
		if (access == FabricParticipants.FLUID_ITEM && count == 1) {
			// public static final ItemAccess<Participant<Fluid>, ReplacingParticipant<ItemKey>> FLUID_ITEM = new ItemAccess<>(Participants.EMPTY.cast());
			//                                                            ^ this generic parameter here is the 'container type', it's the 'inventory' our item is in
			ReplacingParticipant<ItemKey> participant = (ReplacingParticipant<ItemKey>) container;
			return new FluidCellParticipant(participant, key);
		}
		return null;
	}
}
```
Now, let's write FluidCellParticipant
```java
public static class FluidCellParticipant implements Participant<Fluid> {
	public final ReplacingParticipant<ItemKey> context;

	public final Key.Object<ItemKey> current;

	public FluidCellParticipant(ReplacingParticipant<ItemKey> context, ItemKey current) {
		this.context = context;
		this.current = new ObjectKeyImpl<>(current);
	}

	...
}
```
Notice that `current` is of `Key.Object<ItemKey>` the reason for this is that it allows the fluid cell participant to keep track of the "current" item it is. For example, if you were to insert water into a bucket, the `current` item would then become a water bucket, if you were to then extract water from the participant in the same transaction "universe", it would go back to an empty bucket in that transaction universe.

Now let's implement the extract function
```java
@Override
public void extract(@Nullable Transaction transaction, Insertable<Fluid> insertable) {
	ItemKey current = this.current.get(transaction);
	Fluid fluid = Registry.FLUID.get(new Identifier(current.getTag().getString("fluid")));
	if (fluid != Fluids.EMPTY) {
		int amount = current.getTag().getInt("amount");
 		// we create a transaction because we want to make sure our 'inventory' (this.context) has space for our emptied fluid cell
 		// if it doesn't then we want to abort the transaction, otherwise we commit
		try (Transaction action = Transaction.create()) {
			int remainder = amount - insertable.insert(action, fluid, amount);
			ItemKey newKey;
			// what our item would be with the new data
			if (remainder == 0) {
				newKey = ItemKey.of(ITEM);
			} else {
				newKey = current.withTag(current.getTag().toBuilder().putInt("amount", remainder)); 
			}
			// notice that we don't extract the current item and then insert it, and we instead use the 'replace' function
			// this allows certain containers, such as PlayerInventories to have special behavior when swapping items, for example if you are
			// holding an item in your hand, you don't want to remove the item (extract) and then insert the empty item somewhere else in the inventory
			if (!this.context.replace(action, current, 1, newKey, 1)) {
				action.abort();
			}
		}
	}
}
```

The insert function uses the same logic for the transaction
```java
@Override
public int insert(@Nullable Transaction transaction, @NotNull Fluid type, int quantity) {
	if (quantity == 0 || Fluids.EMPTY == type) {
		return 0;
	}
	ItemKey current = this.current.get(transaction);
	Fluid fluid = Registry.FLUID.get(new Identifier(current.getTag().getString("fluid")));
	if (fluid == Fluids.EMPTY || fluid == type) {
		int count = current.getTag().getInt("amount") + quantity;
		try (Transaction action = Transaction.create()) {
			ItemKey newKey = current.withTag(current.getTag().toBuilder().putInt("amount", count).putString("fluid", Registry.FLUID.getId(type).toString()));
			if (!this.context.replace(action, current, 1, newKey, 1)) {
				action.abort();
				return 0;
			} else {
				return quantity;
			}
		}
	}
	return 0;
}
```

Here's some testing code you can slap into the item class
```java
@Override
public ActionResult useOnBlock(ItemUsageContext context) {
	World world = context.getWorld();
	if (!world.isClient) {
		ReplacingParticipant<ItemKey> participant = ((PlayerParticipant) FabricParticipants.FROM_INVENTORY.get().apply(null, context.getPlayer().inventory)).getHandReplacingParticipant(context.getHand());
		Participant<Fluid> fluidCell = FabricParticipants.FLUID_ITEM.get().get(null, ItemKey.of(context.getStack()), 1, participant);
		fluidCell.insert(Transaction.GLOBAL, Fluids.WATER, 100); // should make the fluid cell a 'water cell'
		System.out.println(fluidCell.insert(Transaction.GLOBAL, Fluids.LAVA, 100)); // this should print zero, because u can't insert lava into a water cell
	}
	return ActionResult.CONSUME;
}
```

And there we go, we have our first fluid item, next we'll do a block