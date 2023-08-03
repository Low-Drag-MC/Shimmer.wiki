# Attention

All stuff in this article is hacky way, just for people to have a try, and for shader dev a not good but can work example  
All the example is just intended for feasible test and is far from perfect  

## BSL_v8.2.04

### Block/Fluid Bloom

edit file BSL_v8.2.04/shaders/program/gbuffers_terrain.glsl
![image](https://github.com/Low-Drag-MC/Shimmer/assets/26162862/2e550ffc-3d6e-4295-a0af-ebd9010c5632)

### Colored Light  

edit file shaders.properties   
add the following stuff at the end of that file

```
iris.features.required = ssbo
bufferObject.0 = 65536
bufferObject.1 = 32
shimmer.config.lights = 0
shimmer.config.env = 1
```

edit file BSL_v8.2.04/shaders/program/deferred1.glsl  

![image](https://github.com/Low-Drag-MC/Shimmer/assets/26162862/66e17676-7dfa-498c-8d4f-26ef27eb912a)
![image](https://github.com/Low-Drag-MC/Shimmer/assets/26162862/e0b9dcde-1fa9-40d6-a5c7-a67e9a6c75e8)
![image](https://github.com/Low-Drag-MC/Shimmer/assets/26162862/f5b4c9b6-d172-4bcb-8a11-4e4cfeebe537)
