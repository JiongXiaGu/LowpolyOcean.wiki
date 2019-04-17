# UnderOceanMarkDrawer

_UnderOceanMarkDrawer_ is used with _MeshRenderer_, _MeshFilter_, _UnderOceanEffectOnly Material_. Is the key component to achieve underwater effects.

The role is to mark the area that need to be render as a under water effect.

**Note** : This object is generally not render by a refraction camera and refraction camera.
***

![UnderOceanMarkDrawer](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/UnderOceanMark.PNG)

| Property | Function |
| --- | --- |
| Target | The target to follow, if it is empty, means not to follow. |
| MinOffset | Minimum offset from sea level. |
| MaxOffset | Maximum offset from sea level. |
| WaveHeight | Sea level offset. |
| MarkMaterial | Material using the "LowpolyOcean/MarkUnderOcean" shader. |

## Description

Adjust component position according to camera position relative to sea level.

Blue line : sea level.

Example1 :

![Example1](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/UnderOceanMark_3.PNG)

Example2 :

![Example1](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/UnderOceanMark_4.PNG)

## Image

![1](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/UnderOceanMark_1.PNG)

![2](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/UnderOceanMark_2.PNG)