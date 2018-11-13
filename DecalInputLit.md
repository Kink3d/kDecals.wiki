#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

An HLSL include file used for defining prerequisites needed for rendering Lit Decals. Automatically includes `DecalInput.hlsl`.

For more information on writing custom DecalDefinitions see [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions).

## Uniforms

| Variable     | Type      | Notes                           |
|--------------|-----------|---------------------------------|
| _AlbedoTex   | Texture2D | Albedo texture.                 |
| _NormalTex   | Texture2D | Normal map texture.             |
| _SpecularTex | Texture2D | Specular texture.               |
| _EmissionTex | Texture2D | Emission texture.               |
| _NormalScale | half      | Normal map strength multiplier. |
| _Specular    | half4     | Specular color.                 |
| _Smoothness  | half      | Smoothness value.               |
| _Threshold   | half      | Alpha Clip threshold.           |

## Structs

### DecalSurfaceUnlit

Surface definition for rendering lit Decals.

| Subscript     | Type    | Description           |
|---------------|---------|-----------------------|
| Albedo        | half3   | Decal albedo.         |
| Normal        | half    | Decal normal map.     |
| Specular      | half    | Decal specular.       |
| Smoothness    | half    | Decal smoothness.     |
| Emission      | half    | Decal emission.       |
| Alpha         | half    | Decal transparency.   |

## Functions

### InitializeDecalSurfaceLit
_return DecalSurfaceLit_

Initializes an instance of DecalSurfaceLit with default values.