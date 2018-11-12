#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

Static utility class used by various other classes.

## Public Methods

### GetDirectionToNearestFace
_return Vector3_

Get a direction vector from a Decal to the nearest Collider face.

| Argument | Type        | Description                                   |
|----------|-------------|-----------------------------------------------|
| decal    | Decal       | Decal to use as vector source.                |

### GetDirectionToNearestFace
_return Vector3_

Get a direction vector from a Decal to the nearest Collider face.

| Argument | Type        | Description                                   |
|----------|-------------|-----------------------------------------------|
| decal    | Decal       | Decal to use as vector source.                |
| hitPoint | out Vector3 | The location of the hit on the Collider face. |

### Destroy
_return void_

Safely destroy an Object.

| Argument | Type        | Description         |
|----------|-------------|---------------------|
| obj      | Object      | Object to destroy.  |

### GetAllAssemblySubclassTypes
_return IEnumerable<Type>_

Get all Types in the current Assembly that are subclass of a Type.

| Argument   | Type     | Description                  |
|------------|----------|------------------------------|
| parentType | Type     | Type to return children of.  |

### GetAllAssemblyTypes
_return IEnumerable<Type>_

Get all Types in current Assembly.

### GetAttribute<T>
_return T (Attribute)_

Get the first Attribute of a Type on a certain Type.

| Argument   | Type      | Description |
|------------|-----------|-------------|
| type       | this Type |             |