# Auxiliary Screen

the convenient screen for fast-making shimmer's configuration files  


## Notice

this screen is just for convenience, all the stuff will be cleared  
you need to add the exported for places where shimmer can read  
for example, in the shimmer folder inside the config folder  

_**add a colored light for a block that is not a light source itself is not stable!!!**_  
_**add a colored light for a block that is not a light source itself is not stable!!!**_  
_**add a colored light for a block that is not a light source itself is not stable!!!**_  

you can use **/shimmer dumpLightBlockStates** to dump all light source block

_**bloom is not appliable for transparent fluid like water**_

## Open

enter the command **/shimmer auxiliary_screen**

## Component

![image](https://user-images.githubusercontent.com/26162862/195893403-27efbace-fdb7-47dc-97fb-5b04b83bca7c.png)

This screen has totally six components

1. the input text component is for content input with the functions of _**moving candidates up and down and competition by tab**_  
2. the color pick is based on HSB color space, you can _**right-click to switch mode between H, S, and B**_  
the right-up corner pure color block is the preview for you to confirm the color you choose  
3. the radius slide bar, drag it to change the radius parameter is the current mode support  
4. the cycle mode switch button, supports all features supported by the shimmer  
5. the preview area for the content candidate/content if possible

![image](https://user-images.githubusercontent.com/26162862/195894627-c81840ba-4396-4e36-bde1-a8dde21cbcf0.png)

6. when the content is correct, the four sub button will appear

***

1. the apply button will refresh all shimmer's config and apply the content you added by this screen
2. the add button will add a field according to your current input (for example, input text, color picker, radius,mode)
3. the export button will set your clipboard by all the kinds of stuff you added
4. the clear button will clear all the stuff you're added to this screen

## Example GIF

some color is not right due to the gif having a color limit

![thonk](https://user-images.githubusercontent.com/26162862/195899429-75fb0db4-a919-4a4b-bb0d-b7bb4c8b7222.gif)

