## Support
The main design is used on PC, if it does not turn on reflection, refraction, clip function, it can also run well on mobile devices.
Recommended for platforms that support DX10 or higher.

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
