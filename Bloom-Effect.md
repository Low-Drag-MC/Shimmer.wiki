![Bloom](https://user-images.githubusercontent.com/18493855/170466927-e029d94b-5910-43e2-8cdd-ce4e1787554a.png)
![Lava](https://user-images.githubusercontent.com/18493855/170652323-82c29c51-9769-4685-91f9-4f3d534b56f1.png)

Shimmer provides some bloom effects based on the post-processing framework.
You could add your models with bloom effect.

***

### **How to use**

For non-modders, you can make a block bloom via configuration file.
There is a `shimmer.json` file under the `./config` folder:
```json
{
  "CustomLayer": [
    {
      "block": "minecraft:redstone_wire",
      "layers": ["bloom"]
    },
    {
      "fluid": "minecraft:lava",
      "layers": ["bloom"]
    }
  ]
}
```
Then, you will see the same bloom effect as shown above.

However, it will make the whole block glows. That's obviously not what you want, you just want one part of the model to glow.
You need to make a `MultiLayerModel` ([forge magic model](https://twitter.com/mcjty/status/1008388363336994816?lang=en)) to do it. You should add the bloom part to the `bloom` layer. For example:
```json
{
  "parent": "minecraft:block/block",
  "loader": "forge:multi-layer",
  "layers": {
    "cutout": {
      "parent": "shimmerfire:block/template_campfire"
    },
    "bloom": {
      "parent": "shimmerfire:block/template_campfire_fire",
      "textures": {
        "fire": "shimmerfire:blocks/campfire/campfire_fire_cyan"
      }
    }
  }
}
```

***

### **Java**
For blocks, any model rendered at the `bloom` Layer will have a Bloom effect.

To get the `bloom` layer: `ShimmerRenderTypes.bloom()`

You can do this when you need to add bloom effects to render `Entity`, `BlockEntityRenderer`, and `Particle`:
```java
// a MultiBufferSource for entity or BlockEntityRenderer
PostProcessing.BLOOM_UNITY.postEntity(bufferSource -> { 
    net.minecraftforge.client.ForgeHooksClient.setRenderType(ShimmerRenderTypes.bloom());
    VertexConsumer consumer = bufferSource.getBuffer(ShimmerRenderTypes.bloom());
    renderModel(consumer, finalStack1, blockstate, level, blockpos, finalLight);
    renderModel(consumer, finalStack2, blockstate, level, blockpos, finalLight);
    net.minecraftforge.client.ForgeHooksClient.setRenderType(null);
});

// for particle bloom effect
PostProcessing.BLOOM_UNREAL.postParticle(new BlockParticleOption(ParticleTypes.BLOCK_MARKER, blockstate), 1, 1, 1, 1, 1, 1);
```


