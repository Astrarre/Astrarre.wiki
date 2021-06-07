```groovy
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-components-v0-fabric:<version>'
    //modImplementation 'io.github.astrarre:astrarre-rendering-v0-fabric-lite:<version>' does not jij fapi deps
}
```
**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

This is Astrarre's Component API. It allows developers to attach data to in-game objects, such as entities, players, and more. Astrarre Components are ASM based, they use generated classes to optimize access speed. And they are not statically registered, for convenience. 

At the moment, there are 3 supported attachments, players, entities, and block entities.

**XPrimitve methods can only be used on primitive components**
## Entities
```java
BoolComponent<Entity> BLEEDING = EntityComponentBuilder.entity()
	          .serializePrimitive() // value is serialized with the entity and is copied
	          .syncPrimitive() // synced to client
	          .buildBool(new Identifier("testmod:test_entity"));
CharComponent<Entity> FIRST_NAME_INITIAL = EntityComponentBuilder.entity()
	          .copyPrimitive() // copied when entity is copied/cloned (eg. dimension change)
	          .buildChar(new Identifier("testmod:test_entity"));
```


## Players
Entity Components work on players, however, their behavior may be undesirable.
```java
// attaches an integer to Players
IntComponent<PlayerEntity> INT_PLAYER = PlayerComponentBuilder.player()
	          .serializePrimitive() // states that the int is serialized with the player
	          .syncPrimitive() // states the int is synced to the client
	          .copyInventoryPrimitive() // states the component is copied on death only if keepInventory is on
	          .buildInt(new Identifier("testmod:test_player_int"));
Component<PlayerEntity, Type> PLAYER_CUSTOM = PlayerComponentBuilder.player()
	          .serialize(MyModSerializers.TYPE_SERIALIZER) // cannot use the XPrimitive methods!
                  // FabricSerializer implements Copier
	          .copyAlways(MyModSerializers.TYPE_SERIALIZER) // copied always on death
	          .buildObj(new Identifier("testmod:test_player_type"));
LongComponent<PlayerEntity> INT_PLAYER = PlayerComponentBuilder.player()
	          .copyPrimitive() // entity copy, this is only used on players when going from end -> overworld (probably because of end credits scene)
	          .buildLong(new Identifier("testmod:test_player_long"));

PlayerEntity entity = ...

int get = INT_PLAYER.getInt(entity); // default is 0
INT_PLAYER.setInt(entity, get + 1); // if entity is ServerPlayerEntity, this is synced to the client

Type type = PLAYER_CUSTOM.get(entity);
type.a = 4 + type.a;
PLAYER_CUSTOM.set(entity, type); // if type is mutable, you must Component#set for it to be synced if you have enabled it!
```

## BlockEntities
**The same as Entity, but without copy, since BEs aren't copied**