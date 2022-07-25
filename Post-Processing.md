Post-Processing allows you to render specifc fragments and apply vanilla's PostChain to the rendering result.
It's essentially an extension of the minecraft pipline.

There seven buuilt-in effects. (v0.1.6)
* `bloom_unreal`: bloom effect like the unreal engine
* `bloom_unity`: bloom effect like the unity engine
* `warp`: warp effect
* `vhs`: vhs effect
* `flicker`: flicker effect
* `halftone`: halftone effect
* `dot_screen`: dot screen effect


***
### How to use

```java
PostProcessing effect = PostProcessint.getPost("bloom_unreal");

PoseStack finalStack = RenderUtils.copyPoseStack(poseStack); // have to copy a finalStack for Postprocessing.
effect.postEntity(buffer->{ // rendering with a multibuffersource
  //.... use the buffer and the finalStack here
}); 

effect.postParticle(); // rendering for particles
```

Add effect for the specific **particle** via it's json file.
```json
{
    "shimmer": {
        "effect": "bloom_unreal"
    }
}
```

***
### Create a new Effect

First of all, you have to know how to use the vanilla's Post-Processing:
* [Wiki](https://minecraft.fandom.com/wiki/Shaders#Post-processing_shaders)
* [Guide](https://docs.google.com/document/d/15TOAOVLgSNEoHGzpNlkez5cryH3hFF3awXL5Py81EMk/edit)
* [MC-Shader](https://github.com/ShockMicro/Minecraft-Shaders/wiki/)

```java
// to create a new effect, with its name and location of shaders.
static final PostProcessing NEW_EFFECT = PostProcessing.registerPost("new_effect", new ResourceLocation("namespace:effect_name"));
// "namespace:effect_name" requires a json file in the assets/namespace/shaders/post/effect_name.json
```

***
### Expansions of the vanilla's post

Input target of the specific fragment result: `shimmer:input`.
Output target: `shimmer:output`

Create a target with `Bi-Linear` texture sampling:
```javascript
"targets": [
    {
      "name": "target",
      "bilinear": true,
    },
]
```

Create a target using a scalable size according to the Main Target, the size of the target will be (`scaleSize.width * MainWidth`, `scaleSize.height * MainHeight`):
```javascript
"targets": [
    {
      "name": "target",
      "scaleSize": {
        "width": 0.125,
        "height": 0.125
      }
    },
]
```

Here is an example for the built-in bloom effect:
[Bloom Unreal](https://github.com/Low-Drag-MC/Shimmer/blob/main/Common/src/main/resources/assets/shimmer/shaders/post/bloom_unreal.json)
