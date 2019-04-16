# OceanCameraTask

OceanCameraTask is used with the [Camera](https://docs.unity3d.com/Manual/class-Camera.html), prepare what the shader will use, like RefractionTexture, RefractionDepthTexture, ReflectionTexture, UnderOceanMarkTexture...

***

This class is only responsible for providing the method of temporary texture generation. If more control is needed, the interface "ICameraTaskController" can be rewritten.

![OceanCameraTask](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanCameraTask.PNG)

| Property | Function |
| --- | --- |
| EnableUnderOceanEffect | Does this camera enable underwater effects? default is not enabled |
| OutputColor | **(EditorOnly)** Output the screen with the specified color |
| OutputTexture | **(EditorOnly)** Output the screen with the specified texture |