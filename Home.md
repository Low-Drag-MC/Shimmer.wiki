Welcome to the Shimmer wiki!

*Shimmer is a lib mod for custom coloured lights and post-processing effects.*

**For some AMD graphics with rendering issues, please modify shimmer-client.toml configuration ("MRT Reversed" = true).**

Maven

```gradle
maven {
    url "https://maven.firstdarkdev.xyz/snapshots"
}

// Forge
implementation fg.deobf("com.lowdragmc.shimmer:Shimmer-forge-1.18.2:0.1.1")
// Fabric
implementation fg.deobf("com.lowdragmc.shimmer:Shimmer-fabric-1.18.2:0.1.1")
```
