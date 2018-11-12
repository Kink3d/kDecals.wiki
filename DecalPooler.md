#### BACK > [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API)
---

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