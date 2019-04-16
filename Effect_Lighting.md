# Lighting

Lighting uses built-in [UnityPBS](https://docs.unity3d.com/Manual/shader-StandardShader.html), it looks good for the lowpoly effect. After the new render pipeline come out, new lighting effect may be add.

***
Mode UnityPBS:

![UnityPBS](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Lighting_UnityPBS.PNG) 

Mode UnityPBSAndFresnel :

![UnityPBSAndFresnel](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/Lighting_UnityPBSAndFresnel.PNG)

| Property | Function |
| --- | --- |
| Albedo | The Albedo parameter controls the base color of the surface. [More infos](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterAlbedoColor.html). |
| Specular | [Metallic mode: Metallic Parameter](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterMetallic.html). |
| Smoothness | [Metallic mode: Metallic Parameter](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterMetallic.html). |
| Occlusion | [Occlusion Map](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterOcclusionMap.html) |
| ShadowAttenuation | The intensity of the water receive shadow, the smaller the value, the stronger the shadow. |
| FresnelTexture | Fresnel intensity curve texture, use only alpha channel. |
| Fresnel | Fresnel intensity. |
| FresnelColor | Fresnel color. |

## Methods(HLSL)
Fresnel :
```HLSL
half fresnel = tex2D(FresnelTexture, half4(max(0, dot(worldViewDir, worldNormal)), 0.5, 0, 0)).a;
fresnel = saturate(fresnel * Fresnel);
albedo = lerp(albedo, FresnelColor, fresnel);
```

### More
Standard Shader : https://docs.unity3d.com/Manual/shader-StandardShader.html
