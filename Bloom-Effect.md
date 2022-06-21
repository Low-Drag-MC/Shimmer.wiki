![Bloom](https://user-images.githubusercontent.com/18493855/170466927-e029d94b-5910-43e2-8cdd-ce4e1787554a.png)
![Lava](https://user-images.githubusercontent.com/18493855/170652323-82c29c51-9769-4685-91f9-4f3d534b56f1.png)

Shimmer provides some bloom effects based on the post-processing framework.
You could add your models with bloom effect.

***

### **How to use**

For non-modders, you can add resourcepacks to make model bloom.
There are three ways to add bloom for a model:

1. Add bloom effects for specific blocks and fluids directly in the `config/shimmer.json`.
```json
{
    "BloomBlock": [
    {
      "fluid": "minecraft:lava"
    },
    {
      "block": "minecraft:glowstone"
    },
    {
      "block": "minecraft:redstone_wire"
    },
    {
      "block": "minecraft:redstone_lamp",
      "state": {
        "lit": true
      }
    }
  ]
}
```

2. Add `xxx.png.mcmeta` [meta files](https://minecraft.fandom.com/wiki/Resource_Pack) for bloom textures. It will let all models which use this textures will have the bloom effect.
```json
{
    "shimmer": {
        "bloom": true
    }
}
```

3. Set texture's [tintindex](https://minecraft.fandom.com/wiki/Model) smaller than -100 (exclusive). This quad in the model with the bloom effect.
```json
{
    "ambientocclusion": false,
    "textures": {
        "particle": "block/redstone_dust_dot",
        "line": "block/redstone_dust_dot",
        "overlay": "block/redstone_dust_overlay"
    },
    "elements": [
        {   "from": [ 0, 0.25, 0 ],
            "to": [ 16, 0.25, 16 ],
            "shade": false,
            "faces": {
                "up": { "uv": [ 0, 0, 16, 16 ], "texture": "#line", "tintindex": -101 },
                "down": { "uv": [ 0, 16, 16, 0 ], "texture": "#line", "tintindex": -101 }
            }
        },
        {   "from": [ 0, 0.25, 0 ],
            "to": [ 16, 0.25, 16 ],
            "shade": false,
            "faces": {
                "up": { "uv": [ 0, 0, 16, 16 ], "texture": "#overlay" },
                "down": { "uv": [ 0, 16, 16, 0 ], "texture": "#overlay" }
            }
        }
    ]
}
```

***

### **Java**
For blocks, make your quad's tintIndex smaller than -100 or use the texturespirit with a shimmer mcmeta.

You can do this when you need to add bloom effects to render `Entity`, `BlockEntityRenderer`, and `Particle`:
```java
// a MultiBufferSource for entity or BlockEntityRenderer
PoseStack finalStack = RenderUtils.copyPoseStack(pPoseStack); // we provide a way to copy the poststack
PostProcessing.BLOOM_UNITY.postEntity(bufferSource -> { 
    net.minecraftforge.client.ForgeHooksClient.setRenderType(ShimmerRenderTypes.bloom());
    VertexConsumer consumer = bufferSource.getBuffer(ShimmerRenderTypes.bloom());
    renderModel(consumer, finalStack, blockstate, level, blockpos, finalLight);
    renderModel(consumer, finalStack, blockstate, level, blockpos, finalLight);
    net.minecraftforge.client.ForgeHooksClient.setRenderType(null);
});

// for particle bloom effect
PostProcessing.BLOOM_UNREAL.postParticle(new BlockParticleOption(ParticleTypes.BLOCK_MARKER, blockstate), 1, 1, 1, 1, 1, 1);
```


