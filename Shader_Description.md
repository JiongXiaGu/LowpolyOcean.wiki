The shader section uses [vertex and fragment shaders](https://docs.unity3d.com/Manual/SL-ShaderPrograms.html),  Geometry(DX10&DX11), Tessellation(DX11).

### What's different in DX9, X10, DX11?
1. Because DX11 supports tessellation, the model does not need many vertices to achieve good result. DX10&DX11 support geometry shader, which supports calculation normals on GPU. It does not need to put triangle information into the model and then pass it to GPU like DX9. So the models used by each platform will be different.

### More
Shader Compilation Target Levels : https://docs.unity3d.com/Manual/SL-ShaderCompileTargets.html