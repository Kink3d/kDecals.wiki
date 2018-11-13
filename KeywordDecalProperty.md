#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

Defines a `DecalProperty` of **Keyword** type. This will enable/disable a keyword in the shader. Used when defining properties for a **DecalDefinition**. See [Writing custom DecalDefinitions](https://github.com/Kink3d/SimpleDecals/wiki/Writing-Custom-DecalDefinitions) for more information.

## Fields

| Variable      | Access | Type      | Notes                               |
|---------------|--------|-----------|-------------------------------------|
| displayName   | public | string    | Name to use on ScriptableDecal UI.  |
| referenceName | public | string    | Name of Shader property.            |
| value         | public | bool      | Keyword value                       |