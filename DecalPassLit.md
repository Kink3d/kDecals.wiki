#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

An HLSL include file used for executing the forward pass for lit Decals.

For more information on creating custom DecalDefinitions see [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions).

## Functions

### SampleNormal
_return float3_

Helper method for optional sampling of a normal map.

| Argument       | Type            | Description              |
|----------------|-----------------|--------------------------|
| surface        | DecalSurfaceLit | Surface data.            |
| decalData      | DecalData       | Decal data.              |
| tangentToWorld | float4[3]       | Tangent to world matrix. |

### SampleEmission
_return half3_

Helper method for optional sampling of emission.

| Argument       | Type            | Description              |
|----------------|-----------------|--------------------------|
| surface        | DecalSurfaceLit | Surface data.            |

### PackAttributesToVertexInput
_return VertexInput_

Helper method for creating an instance of `VertexInput`, used for calculating GI in the vertex shader.

| Argument     | Type            | Description         |
|--------------|-----------------|---------------------|
| v            | AttributesDecal | Mesh attributes.    |

### VertexDecal
_return VaryingsDecal_

Vertex shader for lit Decals.

| Argument     | Type            | Description         |
|--------------|-----------------|---------------------|
| v            | AttributesDecal | Mesh attributes.    |

### PackSurfaceToCommonData
_return FragmentCommonData_

Helper method for creating an instance of `FragmentCommonData`, used for calculating GI in the fragment shader.

| Argument       | Type            | Description                       |
|----------------|-----------------|-----------------------------------|
| surface        | DecalSurfaceLit | Surface data.                     |
| decalData      | DecalData       | Decal data.                       |
| tangentToWorld | float4[3]       | Tangent to world matrix.          |
| positionWS     | float3          | Fragment position in world space. |
| viewDir        | float3          | View direction vector.            |

### FragmentDecal
_return float4_

Fragment shader for lit Decals

| Argument     | Type            | Description                            |
|--------------|-----------------|----------------------------------------|
| IN           | VaryingsDecal   | Varyings data from vertex shader.      |