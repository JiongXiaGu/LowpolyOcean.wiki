# Under water effects

Current underwater effects have many limitations, only support _forward_ rendering path.

For objects that need to achieve underwater effects, need use special materials.

Standard shader override has been provided in the project.

You can add underwater effects to your custom shader.

## Example

[ExampleDiffuse.shader](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Examples/ExampleDiffuse.shader)
(I don't know why the format is so ugly after uploading...)

Key piece :
```HLSL

#include "../LPUnderOceanLighting.cginc"

//Necessary keywords
#pragma multi_compile __ LPUNDER_OCEAN_CLIP
#pragma multi_compile __ LPUNDER_OCEAN_LIGHTING
#pragma multi_compile __ LPUNDER_OCEAN_COOKIE
#pragma multi_compile __ LPUNDER_OCEAN_EFFECT

/*
    The underwater effect is achieved by these two macros:
    APPLY_LPUNDER_OCEAN_LIGHTING(pos, worldPos, screenPos, lightDir, lightColor, shadowAtten)
    APPLY_LPUNDER_OCEAN_EFFECT(col, fogCoord, screenPos, pos, worldPos, lightDir, lightColor)
    From "LPUnderOceanLighting.cginc"
*/    

half4 frag (v2f i) : SV_Target
{
    half4 col = tex2D(_MainTex, i.uv);
    col.rgb *= _Color;

    half3 lightDir = normalize(_WorldSpaceLightPos0.xyz);
    half3 lightColor = _LightColor0.rgb;
    float shadowAtten = SHADOW_ATTENUATION(i);

    //Calculate light intensity, shadow attenuation and "cookies"
    APPLY_LPUNDER_OCEAN_LIGHTING(i.pos, i.worldPos, i.screenPos, lightDir, lightColor, shadowAtten)

    half diff = max(0, dot(i.worldNormal, lightDir));
    half3 ambient = saturate(ShadeSH9(half4(i.worldNormal, 1.0)));
    col.rgb *= lightColor * diff * shadowAtten + ambient;

    //Add fog effect
    APPLY_LPUNDER_OCEAN_EFFECT(col.rgb, i.fogCoord, i.screenPos, i.pos, i.worldPos, lightDir, lightColor)
    return col;
}
```
