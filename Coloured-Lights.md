![Coloured lights](https://user-images.githubusercontent.com/18493855/170466919-65ca5b39-7397-45f9-99ed-c9a8d72cec70.png)

_Do you wanna a coloured light, want smooth lighting, render thousands of lights with good performance? Add your own point lights!_

### **How to use**

For non-modders, you can add lighting to your blocks via configuration files. All lights will be compiled in the chunk info while such blocks compiled.
There is a `shimmer.json` file under the `./config` folder:
```json
{
  "LightBlock": [
    {
      "block": "minecraft:sea_lantern",
      "r": 34,
      "g": 255,
      "b": 200,
      "a": 255,
      "radius": 7
    }
  ]
}
```
You can use it to add blocks that emit colored light, light color, and light radius. Isn't that easy?

Java Addon: