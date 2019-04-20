
_Lowpolyocean_ is a low polygon style water shader.

## Description

* Only support **Perspective** camera.

* Shader work at **_Forward_** and **_Deferred_** rendering paths.

* Under water effect is only work at **_Forward_** rendering path.

* Script running version is **.Net4.0**.

* Shader lighting is use "UnityPBS".

* The main design is use on PC, if turn on reflection from buff and turn off refraction, clip function(change at [ProjectSettings](Component_ProjectSettings)), it can also run well on mobile devices.

* Recommended for use on platforms that support DX10 or higher.

* Most calculation are run in GPU.

* Use this tool to help serialization material parameters, and draw shader UI : https://github.com/JiongXiaGu/ShaderAccessor 

* Free update for _Scriptable Render Pipeline_ version.

## DEMO

### PC & Android
* GoogleDrive : https://drive.google.com/drive/folders/1velKf2LdrW4I9dhpaCaa2XS_lD5siBMy
* BaiduDisk : https://pan.baidu.com/s/1i-1KVi470Ro2tEPD6TGuEQ

## UnityAssetStore 
https://assetstore.unity.com/packages/vfx/shaders/directx-11/lowpoly-ocean-134311

## References

Unity Document : https://docs.unity3d.com/Manual/index.html

GPU Gems : https://developer.nvidia.com/gpugems/GPUGems/gpugems_pref01.html

Catlike Coding : https://catlikecoding.com/

Assassin’s Creed III: The tech behind (or beneath) the action : https://www.fxguide.com/featured/assassins-creed-iii-the-tech-behind-or-beneath-the-action/

Reference for HLSL : https://docs.microsoft.com/zh-cn/windows/desktop/direct3dhlsl/dx-graphics-hlsl

Assassin’s Creed: Black Flag – Waterplane : https://simonschreibt.de/gat/black-flag-waterplane/