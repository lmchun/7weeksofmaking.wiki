# June 14th
Today I looked into more passthrough customization and what possibilities there can be.
<br>
I also downloaded Lens Studio to start looking into how to make lenses.

## Lens Studio
- Created a birthday lens as a tutorial.

### Facetuning:    
<img width="1000" alt="facetuning" src="https://user-images.githubusercontent.com/29472755/173705829-03bb1ae0-1d8a-4ff3-be29-34eaa468ce98.png">
<br><br>

(I am not so down with changing the shape of people's faces.)

### Birthday Filter:
<img width="1000" alt="uploading_my_birthday_tutorial_filter" src="https://user-images.githubusercontent.com/29472755/173705923-05a99369-365b-47d8-a85d-c117ba417761.png">

<br>
<br>
Lens Studio's Hello World

***

<!-- ## Research Youtube Videos:
(will be added later)
-->

## Blender&LenStudio - Rendering Optimization

- diving deep into toon shading videos.

Initially doing research if I can even use shaders in lens studio (with baking to [RGB node](https://docs.blender.org/manual/en/latest/render/shader_nodes/converter/shader_to_rgb.html)).

[Rendering Optimization Lens Studio](https://docs.snap.com/lens-studio/references/guides/lens-features/optimization/performance-and-optimization-details/)

### Basics:

- Frame Rate: Generally, you should target 30 FPS for your Lenses. Below are the minimum frame rate performance requirements
- iOS: Lenses should run at 27 FPS at a minimum on iPhone 6 and higher
- Android: Lenses should run at 15 FPS at a minimum on Samsung Galaxy S6 and higher
- Memory: In Snapchat, Lenses should consume a maximum of 150 MB RAM memory. The optimal RAM memory we recommend is under 130 MB
- Lens Size: Once submitted, Lenses should be no more than 8 MB . The Lens size is displayed in the Lens' 
- Texture Size: No texture should exceed 2048 x 2048 resolution
- 3D Models: Try to keep your models under 100,000 triangles , or 60,000 triangles for meshes with joints/skinning for best performance.

(BTW, a lot of their documentation had broken links)

<br>
What file formats allowed:

* obj
* fbx
* png (recommended)
* jpg (for textures)

### Creating a Non-Photo Realistic (NPR) Shader: 

[Mushroom Tutorial Video](https://youtu.be/hBztmFHkNQo)

Look mom I made this.
![second-mushroom-toon](https://user-images.githubusercontent.com/29472755/173738840-3e073837-d45f-45b6-8097-27e84cda1fca.jpg)

This is still in eevee, needs to be converted to a texture if possible.

### Further Questions:
- (how) can I render animated textures?

## Documentation:

- Setting up the wiki
- Creating Subfolder
- Creating organization system