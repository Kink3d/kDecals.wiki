#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

Static Decal generator class. This is the entry point for creating Decal instances at runtime. See [Getting started](https://github.com/Kink3d/SimpleDecals/wiki/Getting-Started) for more information.

## Public Methods

### GetDecal
_return Decal_

Get a Decal instance.

| Argument    | Type            | Description                                                    |
|-------------|-----------------|----------------------------------------------------------------|
| positionWS  | Vector3         | Decal position in World space.                                 |
| directionWS | Vector3         | World space direction/normal vector to use for Decal rotation. |
| decalData   | ScriptableDecal | DecalData to set.                                              |
| usePooling  | bool            | If true the Decal will be taken from a DecalPooler instance.   |

### GetDecal
_return Decal_

Get a Decal instance.

| Argument    | Type            | Description                                                    |
|-------------|-----------------|----------------------------------------------------------------|
| positionWS  | Vector3         | Decal position in World space.                                 |
| directionWS | Vector3         | World space direction/normal vector to use for Decal rotation. |
| scaleWS     | Vector3         | Decal scale in World space.                                    |
| decalData   | ScriptableDecal | DecalData to set.                                              |
| usePooling  | bool            | If true the Decal will be taken from a DecalPooler instance.   |

### GetDecal
_return Decal_

Get a Decal instance.

| Argument    | Type            | Description                                                    |
|-------------|-----------------|----------------------------------------------------------------|
| positionWS  | Vector3         | Decal position in World space.                                 |
| rotationWS  | Vector3         | Decal rotation in World space.                                 |
| decalData   | ScriptableDecal | DecalData to set.                                              |
| usePooling  | bool            | If true the Decal will be taken from a DecalPooler instance.   |

### GetDecal
_return Decal_

Get a Decal instance.

| Argument    | Type            | Description                                                    |
|-------------|-----------------|----------------------------------------------------------------|
| positionWS  | Vector3         | Decal position in World space.                                 |
| rotationWS  | Vector3         | Decal rotation in World space.                                 |
| scaleWS     | Vector3         | Decal scale in World space.                                    |
| decalData   | ScriptableDecal | DecalData to set.                                              |
| usePooling  | bool            | If true the Decal will be taken from a DecalPooler instance.   |

### CreateDecalDirect
_return Decal_

Create a new Decal directly. Does not handle Transform or Renderer setup.

| Argument    | Type            | Description                                                    |
|-------------|-----------------|----------------------------------------------------------------|
| decalData   | ScriptableDecal | DecalData to set.                                              |