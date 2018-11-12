# Decal

The main **Monobehaviour** component for a Decal instance. See [Getting started](https://github.com/Kink3d/SimpleDecals/wiki/Getting-Started) for more information.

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

Activates/Deactivates the Decal.

| Argument | Type | Description                       |
|----------|------|-----------------------------------|
| value    | bool | Activate or deactivate the Decal. |

### SetData
_return void_

Set DecalData for the Decal and refresh its renderer.

| Argument | Type            | Description       |
|----------|-----------------|-------------------|
| value    | ScriptableDecal | DecalData to set. |

### SetTransform
_return void_

Sets a full Decal transform.

| Argument   | Type    | Description                    |
|------------|---------|--------------------------------|
| positionWS | Vector3 | Decal position in World space. |
| rotationWS | Vector3 | Decal rotation in World space. |
| scaleWS    | Vector3 | Decal scale in World space.    |

### SetTransform
_return void_

Sets a full Decal transform (using a direction vector for rotation).

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| positionWS      | Vector3 | Decal position in World space.                                 |
| directionWS     | Vector3 | World space direction/normal vector to use for Decal rotation. |
| scaleWS         | Vector3 | Decal scale in World space.                                    |
| randomRotationZ | Vector3 | If true Decal will be randomly rotated on its local Z axis.    |

# DecalDefinition

Base class for defining a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Public Abstract Methods

### DefineDecal
_return void_

Define the Decal.

| Argument | Type                   | Description                                 |
|----------|------------------------|---------------------------------------------|
| context  | DecalDefinitionContext | Context for setting DecalDefinition values. |

# DecalDefinitionContext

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

# DecalPooler

A **MonoBehaviour** class for pooling of Decals created at runtime. See [Getting started](https://github.com/Kink3d/SimpleDecals/wiki/Getting-Started) for more information.

## Get/Set

| Variable  | Access  | Type             | Notes               |
|-----------|---------|------------------|---------------------|
| Instance  | Get     | DecalPooler      | Singleton instance. |

## Public Methods

### TryGetInstance
_return bool_

Try to get a Decal instance from pools.

| Argument  | Type            | Description                      |
|-----------|-----------------|----------------------------------|
| decalData | ScriptableDecal | DecalData to get an instance of. |
| decal     | out Decal       | Decal instance out.              |

# SerializableDecalProperty

A serializable version of `DecalProperty` that avoids polymorphism. An array of `SerializableDecalProperty` is how properties are stored on a **ScriptableDecal**.

## Fields

| Variable      | Access | Type         | Notes                                      |
|---------------|--------|--------------|--------------------------------------------|
| displayName   | public | string       | Name to use on ScriptableDecal UI.         |
| referenceName | public | string       | Name of Shader property.                   |
| type          | public | PropertyType | Type to serialize property to.             |
| textureValue  | public | Texture2D    | value for use with `TextureDecalProperty`. |
| colorValue    | public | Color        | value for use with `ColorDecalProperty`.   |
| floatValue    | public | float        | value for use with `FloatDecalProperty`.   |
| vectorValue   | public | Vector4      | value for use with `VectorDecalProperty`.  |

## Public Methods

### SetProperty
_return void_

Set the SerializedDecalProperty on a Material.

| Argument | Type     | Description                                     |
|----------|----------|-------------------------------------------------|
| material | Material | Material to set the SerializedDecalProperty on. |

# DecalProperty

Base class for defining non-serialized properties for Decals. Subclasses of this are used when defining properties for a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Fields

| Variable      | Access | Type   | Notes                              |
|---------------|--------|--------|------------------------------------|
| displayName   | public | string | Name to use on ScriptableDecal UI. |
| referenceName | public | string | Name of Shader property.           |

# TextureDecalProperty

Defines a `DecalProperty` of **Texture** type. Used when defining properties for a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Fields

| Variable      | Access | Type      | Notes                               |
|---------------|--------|-----------|-------------------------------------|
| displayName   | public | string    | Name to use on ScriptableDecal UI.  |
| referenceName | public | string    | Name of Shader property.            |
| value         | public | Texture2D | Texture reference.                  |

# ColorDecalProperty

Defines a `DecalProperty` of **Color** type. Used when defining properties for a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Fields

| Variable      | Access | Type      | Notes                               |
|---------------|--------|-----------|-------------------------------------|
| displayName   | public | string    | Name to use on ScriptableDecal UI.  |
| referenceName | public | string    | Name of Shader property.            |
| value         | public | Texture2D | Texture reference.                  |

# FloatDecalProperty

Defines a `DecalProperty` of **float** type. Used when defining properties for a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Fields

| Variable      | Access | Type   | Notes                               |
|---------------|--------|--------|-------------------------------------|
| displayName   | public | string | Name to use on ScriptableDecal UI.  |
| referenceName | public | string | Name of Shader property.            |
| value         | public | float  | float reference.                    |

# VectorDecalProperty

Defines a `DecalProperty` of **Vector** type. Used when defining properties for a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Fields

| Variable      | Access | Type    | Notes                               |
|---------------|--------|---------|-------------------------------------|
| displayName   | public | string  | Name to use on ScriptableDecal UI.  |
| referenceName | public | string  | Name of Shader property.            |
| value         | public | Vector4 | Vector4 reference.                  |