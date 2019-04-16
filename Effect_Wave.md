The waves are simulated using textures, generate wave height by blend texture channels.

***

![Wave](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Effect_Wave.PNG)

| Property | Function |
| --- | --- |
| Texture | Wave texture |
| **Wave0~n** |  |
| _-Rect_ | xy : central point scale, zw : size  |
| _-Angle_ | Rotation angle, using Euler angle. |
| _-HeightPow_ | Height power. height = textureHeight^HeightPow. |
| _-HeightScale_ | Height scale. height *= textureHeight. |
| _-SpeedZ_ | Speed of texture. |
| **Vertex horizontal offset** |  |
| _-Rect_ |  |
| _-Angle_ |  |
| _-OffsetX_ |  |
| _-OffsetY_ |  |
| _-SpeedZ_ |  |

### Method
```HLSL
pow(1, 1);
```