# OceanFollowTarget

The water follows the target, only the XZ axis moves.
***

![OceanFollowTarget](https://github.com/JiongXiaGu/LowpolyOcean/blob/master/Wiki/Images/OceanFollowTarget.PNG)

| Property | Function |
| --- | --- |
| Target | Specify the target to follow. |
| Interval | Move interval. Because the water shader is very depend the mesh, the mesh provided in the project size is 1mx1m, so the formula : _Interval_ = 1 / Mesh subdivision * Transform lossy scale . In the picture above, mesh is use "Plane_100x100", so _Interval_ = 1 / 100 * 600 = 6. |