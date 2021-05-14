# What
A transfer API is a generic API for transferring (shocking I know) fluids, items, anything really, between mods and blocks. Basically a fluid API, and better Inventory API, and whatever else you want in one neat package. 

Astrarre transfer has **bidirectional** compatibility with LBA. When using the item API with the compatibility module (astrarre-transfer-compat-v0) it has bidirectional compatibility with `Inventory`!

# Why
Compatibility, by having one interface for mods to transfer fluids between, pipes and machines from different mods can interact seamlessly

# I'm convinced
```gradle
repositories {
    maven {
        url 'https://storage.googleapis.com/devan-maven/'
    }
}

dependencies {
    ...
    modImplementation 'io.github.astrarre:astrarre-transfer-v0-fabric:<version>'
    // if JiJ
    include('io.github.astrarre:astrarre-access-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-util-v0-fabric:<version>')
    include('io.github.astrarre:astrarre-itemview-v0-fabric:<version>')
    // if want inventory compat, don't worry there is no API
    include('io.github.astrarre:astrarre-transfer-compat-v0-fabric:<version>);
}
```

**Versions can be found on the main [readme](https://github.com/Astrarre/Astrarre/blob/main/README.md) for this project**

[**Video Form**](https://www.youtube.com/watch?v=wED-KK5XEUU&list=PLMlDdPRMbfNx86L4kcLLDW8qOkP7duIUS)

 1) [Part 1 (important)](https://github.com/Astrarre/Astrarre/wiki/Astrarre-Transfer-v0-Part-1:-Transactions)
 2) [Part 2 (Transfering from/to containers)](https://github.com/Astrarre/Astrarre/wiki/Astrarre-Transfer-v0-Part-2:-Transfer)
 3) [Part 3 (custom item fluid container)](https://github.com/Astrarre/Astrarre/wiki/Astrarre-Transfer-v0-Part-3:-Item-API-API)\
 4) [Part 4 (custom block fluid container)](https://github.com/Astrarre/Astrarre/wiki/Astrarre-Transfer-v0-Part-4:-Block-&-Bits)

## I'm not convinced
Read the `justification` spoiler in part 1 of transfer documentation