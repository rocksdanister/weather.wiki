Machine learning is used to generate Depthmap for background.

## Frequently Asked Questions (FAQ)
#### Q. Download failed, what do I do?
First verify that internet is working and try again. The files are hosted on github, some locations or network maybe blocking them.

Download [model.onnx](https://github.com/rocksdanister/lively-ml-models/releases/download/v1.0.0.0/model.onnx) file and copy to:

`C:\Users\<UserName>\AppData\Local\Packages\12030rocksdanister.LivelyWeather_7fdssb32ynezy\LocalState\ML\Midas`

Create directory if it does not exist.

#### Q. How does Depth effect work?
Depth information or Depth Map is generated on the fly when creating the wallpaper. Depth Map shows the distance of object from the camera, in the following example darker region is further away from the camera and brighter near.

<img width="500" src="https://github.com/rocksdanister/lively/assets/17554161/ab64bf01-d839-4fd7-9896-45f4085eeb4f">

Based on this information the image pixels are shifted more when closer and less when further away from camera. 

[App] leverages GPU shaders to shift the pixels for performance.


