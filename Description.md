## Description
* The main design is use on PC, if turn on reflection from buff and turn off refraction, clip function, it can also run well on mobile devices.
Recommended for use on platforms that support DX10 or higher.

* Color space use "Linear", script running version is .Net4.0.

* Shader work in **_Forward_** and **_Deferred_** rendering paths.

* Under water effect is only work in **_Forward_** rendering path.

* Shader lighting is use "UnityPBS".

* Most of the calculation are run in GPU.

* Use this tool for serialization material parameters, and draw shader UI : https://github.com/JiongXiaGu/ShaderAccessor 

## Performance
Performance is mainly consume on refraction camera and reflection camera.
![Profiler](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Profiler.PNG)

### Optimization
If your water doesn't need to receive shadows, you can change the [ProjectSettings](Component_ProjectSettings), set _RenderQueue_ to _Transparent_ and _DepthEffect.RenderMode_ to _Buffer_. See the image below:

![MobileProjectSettings](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/MobileProjectSettings.PNG)

If there are a lot of objects in the scene, this setting can save a lot of performance.

But the price is no shadow on water.
![TransparentOcean](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/TransparentOcean.PNG)

## Update mode

![Flowchart](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Flowchart.jpg)

| Interface | Subclass |
| :---: | --- |
| OceanRendererBase | [OceanRenderer](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_OceanRenderer), [OceanSimpleRenderer](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_OceanSimpleRenderer) |
| OceanDataBase | [OceanData](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_OceanData) |
| UnderOceanDataBase | [UnderOceanData](https://github.com/JiongXiaGu/LowpolyOcean/wiki/Component_UnderOceanData) |
