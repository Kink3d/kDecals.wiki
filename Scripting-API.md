# Decal

## Get/Set

| Variable  | Access  | Type             | Notes                                            |
|-----------|---------|------------------|--------------------------------------------------|
| projector | Get     | Projector        | Decal's Projector component.                     |
| decalData | Get     | ScriptableDecal  | Active definition for this Decal.                |
| material  | Get/Set | Material         | Internal Material. Set generates a new insatnce. |

## Public Methods

### Refresh
_return void_

Refresh the Decal's renderer.

### SetActive
_return void_

| Argument | Type | Description                       |
|----------|------|-----------------------------------|
| value    | bool | Activate or deactivate the Decal. |

Activates/Deactivates the Decal.

### SetData
_return void_

| Argument | Type            | Description       |
|----------|-----------------|-------------------|
| value    | ScriptableDecal | DecalData to set. |

Set DecalData for the Decal and refresh its renderer.

### SetTransform
_return void_

| Argument   | Type    | Description                    |
|------------|---------|--------------------------------|
| positionWS | Vector3 | Decal position in World space. |
| rotationWS | Vector3 | Decal rotation in World space. |
| scaleWS    | Vector3 | Decal scale in World space.    |

Sets a full Decal transform.

### SetTransform
_return void_

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| positionWS      | Vector3 | Decal position in World space.                                 |
| directionWS     | Vector3 | World space direction/normal vector to use for Decal rotation. |
| scaleWS         | Vector3 | Decal scale in World space.                                    |
| randomRotationZ | Vector3 | If true Decal will be randomly rotated on its local Z axis.    |

Sets a full Decal transform (using a direction vector for rotation).