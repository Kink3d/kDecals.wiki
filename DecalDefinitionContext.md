#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

The context class supplied to `DecalDefinition` for use when defining a shader reference and list of `DecalProperty`.

## Get/Set

| Variable | Access  | Type    | Notes                                   |
|----------|---------|---------|-----------------------------------------|
| shader   | Get/Set | string  | Path to shader for the DecalDefinition. |

## Public Methods

### AddDecalProperty
_return void_

Add a DecalProperty.

| Argument | Type          | Description           |
|----------|---------------|-----------------------|
| value    | DecalProperty | DecalProperty to add. |