## Astrarre Access v0
This is Astrarre's API API. It exists to make it easy to write extensible APIs for Minecraft. As a result, this is an extremely abstract API. This serves as a replacement to the traditional "implement interface on BlockEntity". It makes it more flexible and means you don't need mixin to implement mod interfaces on vanilla blocks.
```gradle
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-access-v0:0.0.0'
}
```


### Accesses
`Access` is the main class of the API, its generic parameter is the "getter" function, and the constructor is the "combining function". It is essentially an advanced collection of functions. You can add your own getter functions to it.
The getter function is the function that actually grabs the value, so for example `Function<String, Integer>`.

```java
public class AccessTest { // don't actually use this example, read included access types and providers
	public static final Access<Function<String, Integer>> TEST = new Access<>(IterFunc.NON_NULL);
	public void register() {
		TEST.andThen(s -> {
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
worldAccess.addWorldProviderFunctions(); // adds support for BlockProvider and BlockEntityProvider
worldAccess.forBlock(Blocks.STONE, (WorldFunction.NoBlock<Type>) (dir, world, pos) -> {return ...;}); // registers an API for a specific block
worldAccess.forBlockState(Blocks.FURNACE.getDefaultBlockState().with(Properties.LIT, true), (WorldFunction.NoBlockEntity<Type>) (dir, world, pos, state) -> {return ...;}); // register an API for a specific blockstate
worldAccess.forBlockEntity(BlockEntityType.CHEST, (dir, world, pos, state, entity) -> {return ...;}); // registers an API for a specific BlockEntity

EntityAccess<Type> entityAccess = new EntityAccess<>(); // get API from entities
entityAccess.addEntityProviderFunctions(); // adds support for EntityProvider
entityAccess.forType(EntityType.ARROW, (dir, entity) -> {return ...;}); // registers an API for a specific Entity Type
entityAccess.ifHas(EquipmentSlot.HEAD, Items.IRON_HELMET, (dir, entity) -> {return ...;}); // registers an API for any entity that's wearing an iron helmet on it's head

FunctionAccess<Input, Output> functionAccess = new FunctionAccess<>();
functionAccess.addProviderFunction(); // adds support for Provider
Input myInstance = ...;
functionAccess.forInstance(myInstance, i -> {return ...;}); // registers an API for that specific instance
functionAccess.forClassExact(SomeClass.class, i -> {return ...;}); // registers an API for instances of that specific class (and not subclasses)

BiFunctionAccess<Input1, Input2, Output> biFunctionAccess = new BiFunctionAccess<>();
```