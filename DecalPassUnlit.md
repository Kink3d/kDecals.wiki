#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

An HLSL include file used for executing the forward pass for unlit Decals.

For more information on creating custom DecalDefinitions see [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions).

## Functions

### VertexDecal
_return VaryingsDecal_

Vertex shader for unlit Decals.

| Argument     | Type            | Description         |
|--------------|-----------------|---------------------|
| v            | AttributesDecal | Mesh attributes.    |

### FragmentDecal
_return float4_

Fragment shader for unlit Decals

| Argument     | Type            | Description                            |
|--------------|-----------------|----------------------------------------|
| IN           | VaryingsDecal   | Varyings data from vertex shader.      |