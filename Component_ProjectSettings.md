# ProjectSettings

Some settings that need to be determined before the production start.

***

![ProjectSettings](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/ProjectSettings.PNG)

| Property | Function |
| --- | --- |
| **RenderQueue** | [Rendering Order](https://docs.unity3d.com/Manual/SL-SubShaderTags.html) for water material. |
| *-Opaque* | The render queue is set to be **Opaque** and is generally used in conjunction with "DepthEffect.RenderMode.Camera". |
| *-Transparent* | The render queue is set to be **Transparent** and is generally used in conjunction with "DepthEffect.RenderMode.Buffer". |
| OceanLayer | Water layer, default is the builtin layer4 "water" |
| MarkLayer | Layer for various auxiliary data generation, default is user layer24 |

| DepthEffect. | Function |
| --- | --- |
| **RenderMode** | How to generate a refraction texture |
| *-Camera* | Generate with specific camera, support transparent and geometric rendering queues, can receive shadows. |
| *-Buffer* | Generate with [CommandBuffer](https://docs.unity3d.com/Manual/GraphicsCommandBuffers.html), support transparent only, can't receive shadows, but the performance is relatively cheap. |
| CullingMask | Includes or omits layers of objects to be rendered by the Camera. |
| CameraRenderingPath | Only valid when _RenderMode_ is _Buffer_, generally set to RenderingPath.Forward. |
| TextureScale | Generated texture scale, best set to 1. |
| EnablePointLights | Whether to enable pointlight when generating. |

| Reflection. | Function |
| --- | --- |
| CullingMask | Includes or omits layers of objects to be rendered by the Camera. |
| CameraRenderingPath | generally set to RenderingPath.Forward. |
| TextureScale | Generated texture scale. |
| EnablePointLights | Whether to enable pointlight when generating. |

| OceanClip. | Function |
| --- | --- |
| TextureScale | Generated texture scale, best set to 1. |

| UnderOceanMark. | Function |
| --- | --- |
| TextureScale | Generated texture scale, best set to 1.  |
| UnderOceanFornMark | The value used for this side, just use the default value. |
| UnderOceanBackMark | The same as above. |
| OceanFornMark | The same as above. |
| OceanBackMark | The same as above. |

| Foam. | Function |
| --- | --- |
| EnabledFoamShpereCulling | Whether to enable the _FoamShpere_ function, it can save performance when you turn it off when not needed. |