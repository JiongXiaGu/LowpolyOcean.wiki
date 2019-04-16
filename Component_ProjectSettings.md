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
| CameraRenderingPath | Only valid when _RenderMode_ is _Buffer_, generally set to RenderingPath.Forward |
| TextureScale | Generated texture scale |
| EnablePointLights | Whether to enable pointlight when generating |

| Reflection. | Function |
| --- | --- |
| CullingMask | Includes or omits layers of objects to be rendered by the Camera. |
| CameraRenderingPath | generally set to RenderingPath.Forward |
| TextureScale | Generated texture scale |
| EnablePointLights | Whether to enable pointlight when generating |

| OceanClip. | Function |
| --- | --- |
| TextureScale | |

| UnderOceanMark. | Function |
| --- | --- |
| TextureScale |  |
| UnderOceanFornMark | |
| UnderOceanBackMark | |
| OceanFornMark | |
| OceanBackMark | |

| Foam. | Function |
| --- | --- |
| EnabledFoamShpereCulling |  |