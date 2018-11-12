#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

**ScriptableObject** class for defining Decals that can created as instances. See [Getting started](https://github.com/Kink3d/SimpleDecals/wiki/Getting-Started) for more information.

## Get/Set

| Variable             | Access  | Type                        | Notes                                              |
|----------------------|---------|-----------------------------|----------------------------------------------------|
| decalDefinitionType  | Get     | string                      | Assembly type of active DecalDefinition as string. |
| maxInstances         | Get     | int                         | Max instances to create when using Decal pooling.  |
| shader               | Get     | string                      | Shader used by active DecalDefinition as string.   |
| serializedProperties | Get     | SerializableDecalProperty[] | Serialized properties from active DecalDefinition. |

## Public Methods

### ChangeDefinition
_return void_

Change the active DecalDefinition.

| Argument | Type  | Description               |
|----------|-------|---------------------------|
| value    | Type  | New DecalDefinition type. |