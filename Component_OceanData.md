# OceanData
Responsible for update the water material, provides multiple water data blend and multiple material update.

The water material parameters is save use "ScriptableObject", and the material assignment is use this tool [ShaderAccessor](https://github.com/JiongXiaGu/ShaderAccessor).
***

![OceanData](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanData.PNG)

| Property | Function |
| --- | --- |
| Level | Degree of data blend, can use this method to simulate ocean of different storms. |
| LevelDefinition | Data definition. |
| -_Name_ | Name. |
| -_Threshol_ | Located at 0~1, need to make sure the values at both ends are 0 and 1, and content is sort by this value. |
| -_DataObject_ | Data reference instance. |
| LODQualitys | LOD material definition. |
| -_ModeObject_ | Mode reference instance. |
| -_Material_ | Material using the "LowpolyOcean/LowpolyOcean" shader |
| -_MarkMaterial_ | Material using the "LowpolyOcean/MarkOcean" shader |
| isAutoUpdateMaterial | (EditorOnly)Is the material updated automatically when the data changes? |

## OceanMaterialMode
Save water material keywords, Inherited from "ScriptableObject".
***
![OceanMaterialMode](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanMaterialMode.PNG)

## OceanMaterialData
Save water material data, Inherited from "ScriptableObject".
***
![OceanMaterialData](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanMaterialData.PNG)
