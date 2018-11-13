#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

An HLSL include file used for defining prerequisites needed for rendering Unlit Decals. Automatically includes `DecalInput.hlsl`.

For more information on writing custom DecalDefinitions see [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions).

## Uniforms

| Variable              | Type             | Notes                              |
|-----------------------|------------------|------------------------------------|
| _DecalTex             | Texture2D        | Main Decal texture.                |

## Structs

### DecalSurfaceUnlit

Surface definition for rendering unlit Decals.

| Subscript     | Type    | Description           |
|---------------|---------|-----------------------|
| Color         | half3   | Decal color.          |
| Alpha         | half    | Decal transparency.   |

## Functions

### InitializeDecalSurfaceUnlit
_return DecalSurfaceUnlit_

Initializes an instance of DecalSurfaceUnlit with default values.