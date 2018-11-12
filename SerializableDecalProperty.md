#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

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