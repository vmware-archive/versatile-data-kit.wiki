### This tutorial is step-by-step guide on how to create a GIF as in the example below: 

<img alt="VDK GIF example" src="https://github.com/vmware/versatile-data-kit/blob/main/support/images/versatile-data-kit-cli-retail.gif" width=50% height=auto />
 
## Steps to make a GIF

### Download and set up OBS Studio
 1. Download the [OBS Studio](https://obsproject.com/download).
 2. Create a scene and select `Source -> Window Capture`.
 > "**Tip**" here's a quick tutorial on Window capture (https://youtu.be/IsrHxGVKjHE?t=52)
 3. In the `Window` section select your terminal.
 4. Drag and make the terminal visible on the screen that will be recorded. You can zoom in, zoom out, move the window, etc. 
 5. In `Settings -> Video`, I've set the resolution 1704x1266 (because it matches the output of `vdk --help` command, which initially I wanted to show. It's not that necessary.
 6. Set `Settings -> Output`, to mp4.
 > **Tip:** if you want to use the same terminal colors they are - #6FE9FF and #24272E.
 7. Start recording. You can pause recording once you have a command recorded (I used to clear the screen before I start another command).
 8. When you're done with your recording - Stop the recording, it will automatically be saved.

### Edit your video 
1. You can open any video editing software. I use a free editor - [HitFilm Express](https://fxhome.com/product/hitfilm).
> **Tip:** if you're using another editor, just consider the size of your project (1704x1296) and the colors of the text all the other instructions are HitFilm Express-specific
2. Create a project and set the size of the video to 1704x1296.
3. Import the video you just made.
4. Create a new Media source -> Plane -> Set the color to #24272E.
5. Create text to match your actions 
6. Export the video 
7. Export -> Presets -> Create a new Preset, mp4, Dimensions should be from the source. Save it. 
8. In the Export panel, select the new preset 
9. Press Export -> Export Now -> Contents 

### Convert your video to a GIF
1. Go to [mp4 to GIF converter](https://www.onlineconverter.com/mp4-to-gif)
2. Upload your gif and Convert it.

### Success
Congrats! You have your GIF ready! 

If you want to add it to your documentation, upload it to the [/support/images](https://github.com/vmware/versatile-data-kit/tree/main/support/images)
And use the following way to embed your video in your documentation, you can adjust your size by changing the width: `<img alt="alt text here" src=" URL to your gif " width=70% height=auto />

