
* The [color space](https://docs.unity3d.com/Manual/LinearLighting.html) for all examples is work at "Linear", you can also set the same color space, for better result.

* The [script running version](https://docs.unity3d.com/Manual/dotnetProfileSupport.html) is .Net4.0 .

* Need to provide a layer for rendering auxiliary textures, default is to use the lyaer 24, if you need to change it, see [ProjectSettings](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_ProjectSettings).

* Add Component [OceanCameraTask](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_OceanCameraTask) to any camera that need to render water, and turn off the camera's MSAA option (because some effects are not supported)

* Make sure that [ProjectSettings](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_ProjectSettings) is initialized at runtime, the associated values will use the default. all examples will be initialized in the Component [OceanController](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_OceanController).


| Color space | Script running version |
| :---: | :---: |
| ![Color space](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/ColorSpace.PNG) | ![Script running version](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/ScriptRunningVersion.PNG) |

| Layer | Camera |
| :---: | :---: |
| ![Layer](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Layers.PNG) | ![Camera](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanCameraTask.PNG) |
