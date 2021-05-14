## Astrarre Access v0
This is Astrarre's API API. It exists to make it easy to write extensible APIs for Minecraft. As a result, this is an extremely abstract API. This serves as a replacement to the traditional "implement interface on BlockEntity". It makes it more flexible and means you don't need mixin to implement mod interfaces on vanilla blocks.

### Essentially, it is a more extensible replacement for `ThingBlockProvider` (making interfaces to implement on Blocks and Items)

```gradle
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-access-v0-fabric:<version>'
    // if JiJ
    include(modImplementation('io.github.astrarre:astrarre-access-v0-fabric:<version>'))
    include('io.github.astrarre:astrarre-util-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-itemview-v0-fabric:<version>')
}
```
**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

### Accesses
`Access` is the main class of the API, its generic parameter is the "getter" function, and the constructor is the "combining function". It is essentially an advanced collection of functions. You can add your own getter functions to it.
The getter function is the function that actually grabs the value, so for example `Function<String, Integer>`.

```java
public class AccessTest { // don't actually use this example, read included access types and providers
	public static final Access<Function<String, Integer>> TEST = new Access<>(getters -> string -> {
		for(Function<String, Integer> function : getter) {
			Integer result = function.apply(string);
			if(result != null) {
				return result;
			}
		}
		return null;
	});
	public void register() {
		TEST.andThen(s -> { // adds a new getter function
			if(s.contains("hello")) {
				return 1;
			}
			return null;
		});
		Assert.assertEquals(TEST.get().apply("hello there!"), new Integer(1));
		Assert.assertEquals(TEST.get().apply("general kenobi!"), null);
	}
}
```

### Included Access Types
Here's a quick crash course on the provided `Access` subclasses that add extra functionality
```java
// default constructor chooses first non-null value
WorldAccess<Type> worldAccess = new WorldAccess<>(); // get API from blocks
// analog: HopperBlockEntity#getInventoryAt == WorldAccess<Inventory>
worldAccess.addWorldProviderFunctions(); // adds support for BlockProvider and BlockEntityProvider
worldAccess.forBlock(Blocks.STONE, (WorldFunction.NoBlock<Type>) (dir, world, pos) -> {return ...;}); // registers an API for a specific block
worldAccess.forBlockState(Blocks.FURNACE.getDefaultBlockState().with(Properties.LIT, true), (WorldFunction.NoBlockEntity<Type>) (dir, world, pos, state) -> {return ...;}); // register an API for a specific blockstate
worldAccess.forBlockEntity(BlockEntityType.CHEST, (dir, world, pos, state, entity) -> {return ...;}); // registers an API for a specific BlockEntity

EntityAccess<Type> entityAccess = new EntityAccess<>(); // get API from entities
// analog: HopperBlockEntity#getInventoryAt == EntityAccess<Inventory>
entityAccess.addEntityProviderFunctions(); // adds support for EntityProvider
entityAccess.forType(EntityType.ARROW, (dir, entity) -> {return ...;}); // registers an API for a specific Entity Type
entityAccess.ifHas(EquipmentSlot.HEAD, Items.IRON_HELMET, (dir, entity) -> {return ...;}); // registers an API for any entity that's wearing an iron helmet on it's head

ItemAccess<ContainerType, Type> itemAccess = new ItemAccess<>();
// analog: DyeableItem == ItemAccess<Void, DyeableItem>
// analog: inventory from shulker == ItemAccess<Inventory, Inventory>
// example: fluid participant with inventory == ItemAccess<Inventory, Participant<Fluid>>
// example: fluid participant with item participant == ItemAccess<Participant<Item>, Participant<Fluid>>
itemAccess.addItemProviderFunctions(); // adds support for ItemProvider
itemAccess.forItem(Items.ARROW, (direction, key, count, container) -> {return ...;}
itemAccess.forItemKey(ItemKey.of(...), (direction, key, count, container) -> {return ...;}

FunctionAccess<Input, Output> functionAccess = new FunctionAccess<>();
functionAccess.addProviderFunction(); // adds support for Provider
Input myInstance = ...;
functionAccess.forInstance(myInstance, i -> {return ...;}); // registers an API for that specific instance
functionAccess.forClassExact(SomeClass.class, i -> {return ...;}); // registers an API for instances of that specific class (and not subclasses)

BiFunctionAccess<Input1, Input2, Output> biFunctionAccess = new BiFunctionAccess<>();
```

### Querying
This is how to get API from Accesses
```java
WorldAccess<Type> worldAccess = ...
Type a = worldAccess.get().get(Direction.XYZ, world, pos);
Type b = worldAccess.get().get(Direction.XYZ, world, pos, state /*the blockstate at that position if you already have the value*/);
Type c = worldAccess.get().get(Direction.XYZ, world, pos, state, entity /*the blockentity at that position if you already have the value*/);
BlockCache cache = BlockCache.getOrCreate(world, pos); // check the javadocs for this class
Type type = cache.get(worldAccess, Direction.XYZ);

EntityAccess<Type> entityAccess = ...
Type d = entityAccess.get().get(Direction.XYZ, entity);

FunctionAccess<Input, Output> functionAccess = ...
Output e = functionAccess.get().apply(input); 

BiFunctionAccess<Input1, Input2, Output> biFunctionAccess = ...
Output f = biFunctionAccess.get().apply(input1, input2);
```

### Providers
These are functions you implement on classes to interface with API API, they must have their respective `addProviderFunction`s enabled
```java
public class MyBlockEntity extends BlockEntity implements BlockEntityProvider {
	public Type myApi = ...;
	@Override
	public @Nullable Object get(Access<?> access, Direction face) {
		if(access == MyAccesses.SOME_ACCESS && someCondition) {
			return this.myApi;
		}
		return null;
	}
}
```

```java
public class MyBlock extends Block implements BlockProvider<BlockApi> {
	@Override
	public @Nullable Object get(Access<?> access, Direction face, BlockState state, World world, BlockPos pos) {
		if(access == MyAccesses.SOME_ACCESS && someCondition) {
			return new MyBlockApi();
		}
		return null;
	}
}
```

```java
public class MyEntity extends Entity implements EntityProvider {
	public Type myApi = ...;
	@Override
	public @Nullable Object get(Access<?> access, Direction face) {
		if(access == MyAccesses.SOME_ACCESS && someCondition) {
			return this.myApi;
		}
		return null;
	}
}
```

```java
public class MyItem implements ItemProvider {
	@Override
	public @Nullable Object get(Access<?> access, Direction direction, ItemKey key, int count, Object container) {
		if(access == MyAccesses.SOME_ACCESS && someCondition) {
			return new MyItemApi(direction, key, count, container);
		}
		return null;
	}
}
```

```java
public class MyObject implements Provider {
	public Type myApi = ...;
	@Override
	public @Nullable Object get(Access<?> access) {
		if(access == MyAccesses.SOME_ACCESS && someCondition) {
			return this.myApi;
		}
		return null;
	}
}
```

### Interdependency
Accesses can depend on other Accesses, even circularly:
```java
Access<Type> a = ...
Access<Type> b = ...
// this is valid
a.dependsOn(b);
b.dependsOn(a);
```
And you can map between Accesses of different types
```java
Access<TypeA> a = ...
Access<TypeB> b = ...
a.dependsOn(b, a -> TypeB.fromA(a));
b.dependsOn(a, b -> TypeA.fromB(b));
```