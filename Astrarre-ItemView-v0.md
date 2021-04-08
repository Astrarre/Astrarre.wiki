## Astrarre-ItemView-v0
This is Astrarre's NBT and ItemStack abstractions. It allows for type-safe lists which don't exist in Minecraft's APIs.

## NBTagView
NBTagView is an unmodifiable tag. To convert a Minecraft tag to an NBTagView, there are 2 methods
```java
CompoundTag tag = new CompoundTag(); // or NbtCompound
NBTagView view = FabricViews.view(tag); // view-only, but mutations of `tag` will affect this instance
NBTagView immutable = FabricViews.immutableView(tag); // view-only, and immutable, mutating `tag` will have no effect on this
CompoundTag sameTag = view.toTag();
assert sameTag == tag;
CompoundTag itag = immutable.toTag();
itag.putInt("hello", 0); // throws exception
```

There is also a builder
```java
NBTagView immutable = NBTagView.builder().putInt("hello", 1).build();
```

### type-safe lists
```java
List<String> list = view.get("hello", NBTType.listOf(NBTType.STRING));
```

## ItemKey
ItemKey is like ItemStack but without an amount, it is also immutable
```java
ItemStack stack = ...
Item item = ...
ItemKey key = ItemKey.of(stack);
ItemKey key2 = ItemKey.of(item);
```

## Serializer
A small serialization/deserialization API for astrarre
```java
Serializer<Id> ID = Serializer.of(t -> Id.create(t.asString()), v -> NbtValue.of(NBTType.STRING, v.toString()));
```
