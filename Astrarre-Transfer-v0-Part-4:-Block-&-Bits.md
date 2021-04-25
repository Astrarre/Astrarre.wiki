Let's make a fluid tank
<details> <summary> Skeleton Code </summary>

We'll be working inside the block entity class
```java
public class MyTankBlock extends Block implements BlockEntityProvider {
	public MyTankBlock(Settings settings) {
		super(settings);
	}

	@Nullable
	@Override
	public BlockEntity createBlockEntity(BlockView world) {
		return new Tile();
	}

	public static class Tile extends BlockEntity {
		public Tile() {
			super(TestModMain.TANK_TYPE);
		}
	}
}
```
</details>

First, let's chose our participant class, we'll be using `FixedObjectVolume` because this is a tank, and tell Astrarre that we have a tank.
```java
public static class Tile extends BlockEntity implements io.github.astrarre.access.v0.fabric.provider.BlockEntityProvider {
	public FixedObjectVolume<Fluid> volume = new FixedObjectVolume<>(Fluids.EMPTY, Droplet.BOTTLE * 2);
	...

	@Override
	public @Nullable Object get(Access<?> access, Direction direction) {
		if(access == FabricParticipants.FLUID_WORLD) {
			return this.volume;
		}
		return null;
	}
}
```

next is some basic serialization/deserialization code
```java
public static class Tile extends BlockEntity implements io.github.astrarre.access.v0.fabric.provider.BlockEntityProvider {
	//...
	@Override
	public CompoundTag toTag(CompoundTag tag) {
		FixedObjectVolume.fixedSerializer(Fluids.EMPTY, FabricSerializers.FLUID).save((NBTagView.Builder) tag, "tank", this.volume);
		return super.toTag(tag);
	}
	@Override
	public void fromTag(BlockState state, CompoundTag tag) {
		this.volume = FixedObjectVolume.fixedSerializer(Fluids.EMPTY, FabricSerializers.FLUID).read(FabricViews.view(tag), "tank");
		super.fromTag(state, tag);
	}
	// ...
}
```

And that's it!