# Transactions
In an ideal transfer API, you would clone all the containers you want to do operations from, do operations on them (eg. extract fluids) and if the result is acceptable, merge the containers with their real counterparts or if it's not acceptable, delete the clones. Transactions allow you to do this, but without sacrificing much performance. 
<details>
<summary>Justification 

(Not important for API, all u need to know is that transactions **good** simulation **bad**)</summary>

### [Video](https://youtu.be/wED-KK5XEUU)
## Why?
To understand why Transactions are superior, we first have to understand the alternatives.
### Direct
This is by far the simplest but also the most limited, direct means there is no way of checking beforehand how much resource can be extracted from a container. You can only extract, and you are expected to deal with the remainder.
<details>
  <summary>Example API Surface</summary>

```java
public interface Participant<T> {
	/**
	 * @return the amount drained
	 */
	int drain(Insertable<T> resource, int amount);
	/**
	 * @return the amount inserted **NOT** the remainder
	 */
	int insert(T resource, int amount);
}
```
</details>
This doesn't cut it for buckets for example, who can only transfer in full amounts. If a bucket tried to insert 1 bucket's worth of fluid (81,000 droplets) and the target container could only take say, 40,000 droplets, there would be nowhere the bucket could put the extra 41,000 droplets.

### Simulation
Simulation is also very simple and is the most common transfer API type (forge, LBA), and implementation is easy as well. However, it also has problems
<details><summary>Example API Surface</summary>

```java
public interface Participant<T> {
	/**
	 * @param action if action == Action.SIMULATE, return what the container *would* return if you were to actually extract from it, but do not mutate the container
	 * @return the amount drained
	 */
	int drain(Insertable<T> resource, int amount, Action action);
	/**
	 * @return the amount inserted **NOT** the remainder
	 */
	int insert(T resource, int amount, Action action);
}
```
</details>
However, this has its own issues [(old writeup)](https://github.com/Devan-Kerman/Stuff-And-Things-API/wiki/Transactions).
If you've ever played modded Minecraft with AE2 you've probably combined a compacting storage drawer and a storage bus.

  - <details><summary>What's a compacting storage drawer / ME system?</summary>

    ![test](https://external-preview.redd.it/YKKjnFNmd48Ppe9RMnmvShpGYNDrzzVu6f0YvAS76_8.png?auto=webp&s=420f27fff9ef552a485121b4584acd5002a60315)
    A compacting storage drawer is a block from a [mod](https://www.curseforge.com/minecraft/mc-mods/storage-drawers). If you were to put 9 iron ingots into the drawer, you could take out one block (leaving nothing in the drawer behind).
    An the autocrafting system example is the [AE2 mod](https://www.curseforge.com/minecraft/mc-mods/applied-energistics-2)
    </details>
Imagine if you put one iron block into the storage drawer, the auto-crafting system would see 1 iron block, 9 iron ingots, and 81 nuggets. Now let's say you have a recipe for 9 ingots = 1 block and you tell the auto-crafting system to give you 2 blocks. AE2 will first simulate extracting 1 iron block from the storage drawer and the storage drawer will say I have 1 iron block. Then it will simulate extracting 9 iron ingots (for the recipe), and the storage drawer will say it has 9 iron ingots. So the ME system will *think* it has everything it needs, but as we will see, it won't.
<details>
  <summary>Psudocode</summary>

```java
int requestedIronBlocks = 2
int iron_blocks = storageDrawer.extract(IRON_BLOCK, 64, Action.SIMULATE); // 1
requestedIronBlocks -= iron_blocks; // we can get 1 iron block from storage
int iron_ingots = storageDrawer.extract(IRON_BLOCK, 64, Action.SIMULATE); // 9
requestedIronBlocks -= iron_ingots / 9; // and craft one from the 9 ingots we have (nope)
```
</details>
**BUT** when the auto-crafting system goes to actually extract 1 iron block from the drawer, the drawer will convert the 9 iron ingots that "has" into the iron block that it told the auto-crafting system it had, which then leaves 0 iron ingots for the AE system to craft with! The solution is to have some kind of mechanism to store the state of the container from one check to another. The storage drawer would extract from its "virtual state", in this case, the storage drawer would extract 1 iron block from its "virtual state", which would leave 0 iron ingots in its "virtual state". When the auto-crafting system checks if there are 9 ingots in the system, it asks the storage drawer to extract 9 ingots from its virtual state and gets 0, so it knows that the recipe would fail ahead of time!
</details>

# Virtual State
Virtual State is the easiest form to document how transactions work, so we'll go over that first. The virtual state is what the name suggests, a 'fake copy' of the current state that can be operated on. For example, let's say you extract 1/3 of a bucket from a cauldron twice, the cauldron would create a virtual state of itself and extract from that, then extract again. If you wanted to ensure you got exactly 2/3 of a bucket, and you did, then you would commit the transaction, but if it wasn't a cauldron but a tank with 1/2 buckets of fluid in it, you would abort the transaction, causing the virtual states to be discarded.
![transaction](https://github.com/Astrarre/Astrarre/blob/main/wiki/transfer_tut_0.png?raw=true)
### [Video](https://www.youtube.com/watch?v=ktFFjpHWYMQ&lc=UgyoBcIGGNxiPJw66It4AaABAg)

