# OceanClipMarkDrawer
Mark the area that need to be clip. Use in these effects : [Clip](Effect_Clip) and [Under Ocean Effect Clip](UnderOceanEffect_Clip).

Compare the depth of the object and the depth texture, use clip() to clip the specified area.
***

![OceanClipMarkDrawer](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer.PNG)

| Property | Function |
| --- | --- |
| Mesh | Mesh for draw. |
| Material | Material for draw, material use "LowpolyOcean/MarkOceanClip" shader. |

## Shader "LowpolyOcean/MarkOceanClip"

![Shader](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_3.PNG)

| **Ocean** or **Under Ocean** | Function |
| --- | --- |
| FronSide | Specify operation of the front side. |
| BackSide | Specify operation of the back side. |

| Property | Function |
| --- | --- |
| Off | Do nothing. |
| ClipFron | Clip those pixels that are smaller than the area. |
| ClipBack | Clip those pixels that are larger than the area.  |

## Example
Example scene "BoatOceanClip"

You can imagine that don't need to display water areas are packed in a "bucket".

Pay attention to the normal direction of the "bucket" models(red line).

![Bucket](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_1.PNG)
![Cover](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_2.PNG)

Some time like this(Shipwreck), you need to close this component.
```C#
OceanClipMarkDrawer drawer = GetComponent<OceanClipMarkDrawer>();
drawer.enabled = false;
```

![Cabin](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_7.PNG)

![Cabin](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_8.PNG)

## Effect
In the "bucket":

![Cabin](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_4.PNG)

Will not affect the underwater effect:

![Under water](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_6.PNG)

You can also put a water that has the clip function turned off:

![Other water](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanClipMarkDrawer_5.PNG)

