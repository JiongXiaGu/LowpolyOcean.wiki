# Wave

The waves are simulated using textures, generate wave height by blend texture channels.

***

![Wave](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Effect_Wave.PNG)

| Property | Function |
| --- | --- |
| Texture | Wave texture. save different wave map in each color channel. |
| Angle | Wave angle, using Euler angle. |
| **Wave0~2** | Color channel _r, g, b_ |
| _-Rect_ | Relative to the size of the world, xy : central point scale, zw : size.  |
| _-Angle_ | Rotation angle, using Euler angle. |
| _-HeightPow_ | Height power. _resultHeight = textureHeight^HeightPow_. |
| _-HeightScale_ | Height scale. _resultHeight *= textureHeight_. |
| _-SpeedZ_ | Movement speed. **Note**: Speed will have different effect depend on the size(Rect.zw).  |
| **Vertex horizontal offset** | Color channel _a_ |
| _-Rect_ | Relative to the size of the world, xy : central point scale, zw : size. |
| _-Angle_ | Rotation angle, using Euler angle. |
| _-OffsetX_ | scale of x-direction offset. |
| _-OffsetY_ | scale of y-direction offset. |
| _-SpeedZ_ | Movement speed. **Note**: Speed will have different effect depend on the size(Rect.zw). |

## Methods(HLSL)
Wave0~n:
```HLSL
float2 uv = GetWorldWaveUV(worldPos.xz, Angle + currentAngle, Rect);
uv.y -= SpeedZ * OceanTime;
float resultHeight = pow(GetWaveTexture(uv).anyChannel, HeightPow) * HeightScale;
resultHeight += worldPos.y;
```
Vertex horizontal offset:
```HLSL
float2 uv = GetWorldWaveUV(worldPos.xz, Angle + currentAngle, Rect);
uv.y -= SpeedZ * OceanTime;
worldPos.xz += float2(OffsetX, OffsetY) * GetWaveTexture(uv).anyChannel;
```

## Image

![Wave_1](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Wave_1.PNG)
![Wave_2](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Wave_2.PNG)
![Wave_3](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Wave_3.PNG)
![Wave_4](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Wave_4.PNG)
![Wave_5](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Wave_5.PNG)
![Wave_6](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Wave_6.PNG)