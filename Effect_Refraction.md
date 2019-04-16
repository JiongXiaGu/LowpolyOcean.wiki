# Refraction

The resources required for refraction are provided by [OceanCameraTask](Component_OceanCameraTask), and the specific details can be set in [ProjectSettings](Component_ProjectSettings).

***

Mode Simple:

![Simple](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Refraction_Simple.PNG)

Mode Full:

![Full](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Refraction_Full.PNG)


| Property | Function |
| --- | --- |
| Clarity | Water clarity, the smaller the value, the more transparent the water. |
| DeepColor | Deep water color, the specific calculation see the formula below. |
| Offset | The refractive offset effect, shift the refractive content along the water surface normal. |

## Formula(HLSL)
ResultColor:
```HLSL
float fogFactor = GetOceanFogFactor(Clarity, oceanDepth);
color = lerp(color, DeepColor.rgb, (1 - fogFactor) * DeepColor.a);
color = lerp(color, refractionColor, fogFactor);
```

## Image

Mode Simple:

![Simple](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Refraction_Simple_1.PNG)

Mode Full:
![Full](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Refraction_Full_1.PNG)


