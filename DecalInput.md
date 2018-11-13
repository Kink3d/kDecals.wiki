#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

An HLSL include file used for accessing base level Decal rendering. Automatically included from [DecalInputUnlit](https://github.com/Kink3d/SimpleDecals/wiki/DecalInputUnlit) and [DecalInputLit](https://github.com/Kink3d/SimpleDecals/wiki/DecalInputLit).

For more information on creating custom DecalDefinitions see [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions).

## Uniforms

| Variable              | Type             | Notes                              |
|-----------------------|------------------|------------------------------------|
| _Axis                 | int              | Projection axis set from Decal.cs. |
| unity_Projector       | float4x4         | Projection matrix.                 |
| _Linear_Clamp_sampler | SamplerState     | Sampler used for Decal sampling.   |

## Structs

### AttributesDecal

Mesh attributes used for Decals. Attributes used for lighting are guarded behind the `_LIGHTING` keyword.

| Subscript     | Type    | Description           |
|---------------|---------|-----------------------|
| vertex        | float4  | Mesh vertex.          |
| normal        | float3  | Mesh normal.          |
| texcoord0     | half4   | Mesh UV.              |
| texcoord1     | half4   | Static Lightmap UV.   |
| texcoord2     | half4   | Dynamic Lightmap UV.  |
| tangent       | half4   | Mesh tangent.         |

### VaryingsDecal

Varyings sent between vertex and fragment shaders. Varyings used for lighting are guarded behind the `_LIGHTING` keyword.

| Subscript           | Type      | Description                     |
|---------------------|-----------|---------------------------------|
| positionCS          | float4    | Vertex position in clip space.  |
| normalOS            | float3    | Vertex normal in object space.  |
| uv0                 | float4    | Projection UV.                  |
| tangentOS           | float4    | Vertex tangent in object space. |
| uv1                 | half4     | Mesh UV0.                       |
| positionWS          | float4    | Vertex position in world space. |
| viewDir             | float4    | View direction vector.          |
| tangentToWorld      | float4[3] | Tangent to world matrix.        |
| ambientOrLightmapUV | half4     | SH probe value or Lightmap UV.  |
| fogCoord            | float4    | Fog coordinates.                |

### DecalData

Data structure required for sampling Decals using the `SampleDecal` function.

| Subscript     | Type    | Description                   |
|---------------|---------|-------------------------------|
| normalOS      | float3  | Decal normal in object space. |
| uv0           | float4  | Projection UV.                |

## Functions

### PackVaryingsToDecalData
_return DecalData_

Creates a `DecalData` from a `VaryingsDecal` struct. `DecalData` is required for sampling Decals using the `SampleDecal` function.

| Argument  | Type            | Description                      |
|-----------|-----------------|----------------------------------|
| IN        | VaryingsDecal   | VaryingsDecal to use for input.  |

### SampleDecal
_return float4_

Samples a Decal texture and clamps within projection axis.

| Argument     | Type            | Description                            |
|--------------|-----------------|----------------------------------------|
| decalData    | DecalData | DecalData containing projection/vertex data. |
| decalTexture | Texture2D | Decal texture to sample.                     |
| defaultColor | float4    | Color to fall back to outside projection.    |