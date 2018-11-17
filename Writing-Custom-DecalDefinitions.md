#### BACK > [Home](https://github.com/Kink3d/kDecals/wiki)
---

## Introduction

This page aims to trach you how to create custom **Decal Definitions** for use your your problem. A **Decal Definition** defines the properties and rendering behaviour of a Decal. Creating a new **Decal Definition** requires creating a C# script (the definition) and a shader for performing rendering.

## C# Decal Definition

To define a Decal in C# you must create a class that inherits from `DecalDefinition`. To acess this add a `using` directive for `kTools.Decals`. You must also apply the `DecalDefinition` attribute. This attribute defines the local of the **Decal Definition** in the **Definition** menu on a **Scriptable Decal**. Your class now requires overriding the abstract method `DefineDecal`, which takes an `out DecalDefinitionContext` argument `context`. This context is how you supply a shader reference and list of properties to the Decal. Create a new `DecalDefinitionContext` within the method and set the variable `shader` to the shader path you are going to use later.

![alt text](https://github.com/Kink3d/kDecals/blob/master/Source/Images/WritingCustomDecalDefinitions00.PNG?raw=true)
_Your script should now look like this._

Next you may choose to add any decal properties to the context. These define properties on the **Scriptable Decal** and link them to properties of the same name in the shader. For a full list of types of **Decal Property** check the [Scripting API](https://github.com/Kink3d/SimpleDecals/wiki/Scripting-API).

![alt text](https://github.com/Kink3d/kDecals/blob/master/Source/Images/WritingCustomDecalDefinitions01.PNG?raw=true)
_An example of a Decal Definition with a keyword and a texture._

## Decal shader

When you are done defning your Decal Definition class in C# its time to write your shader. First you should define your properties. For correct projection you **must** include the `Int` type property `_Axis` in all decals. Other than that you should add properties that match the **Decal Properties** you defined in C# in the last step. Bear in mind properties custom to your shader also require a uniform, but properties that match the `DecalSurface` you are using (if you choose to use one) do not require a uniform. For more information on **Decal Surfaces** see below.

![alt text](https://github.com/Kink3d/kDecals/blob/master/Source/Images/WritingCustomDecalDefinitions02.PNG?raw=true)
_An example of a Decal shader properties._

Next you should declare your subshader and pass definition. This is much like any other shader, and doesnt require any special attention.

![alt text](https://github.com/Kink3d/kDecals/blob/master/Source/Images/WritingCustomDecalDefinitions03.PNG?raw=true)
_An example of a transparent blend Decal shader setup._

Now we need to define the `CGPROGRAM`. But here you need to make a decision. You can choose to use the surface abstraction that is included for either lit or unlit Decals, or you can write a completely custom vert/frag shader. If you choose the last option you can define the vert/frag program as you would with any shader.

If you choose to use one of the built in surface abstractions then you should follow these instructions carefully. First define the shader features. The following shader features are supported by the in built surface abstractions. Bear in mind a `KeywordDecalProperty` of matching name is required for enabling these features.

### Unlit
- _FOG (enables fog, requires `multi_compile_fog`)

### Lit
- _FOG (enables fog, requires `multi_compile_fog`)
- _NORMALMAP (enables use of `surface.Normal` input)
- _EMISSION  (enables use of `surface.Emission` input)
- _SPECGLOSSMAP (requires user definition)
- _ALPHATEST (enables alpha testing

See the built in Decal shaders on more information on using these features in your custom Decals.

Next define the vertex and fragment programs as `VertexDecal` and `VertexFragment`. These will automatically map to the correct programs depending on which lighting mode you choose.

You can also define a custom fog color by defining `FOG_COLOR` as a custom `float4` value. See the built in `Unlit/Additive` and `Unlit/Multiply` for examples.

![alt text](https://github.com/Kink3d/kDecals/blob/master/Source/Images/WritingCustomDecalDefinitions04.PNG?raw=true)
_Your shader should now look something like this._

Finally we must choose the surface abstraction and define the surface. It is **very** important to define the include files in the correct places. **Before** you define the surface you should include either `Shader/Library/DecalInputUnlit.hlsl` or `Shader/Library/DecalInputLit.hlsl` depeneding on which surface type you wish to use.

Next you must define the function `DefineDecalSurface` of return type `void`. It requires two arguments; `DecalData` type `decalData` and an `inout DecalSurfaceUnlit` (or `DecalSurfaceLit` for lit Decals) type `surface`. The `DecalData` contains the UV coordinates and projection values required for sampling and surface struct is where you input your surface properties. For a list of properties available in each surface type see [DecalInputUnlit](https://github.com/Kink3d/SimpleDecals/wiki/DecalInputUnlit) and [DecalInputLit](https://github.com/Kink3d/SimpleDecals/wiki/DecalInputLit). 

For convenience when sampling textures for Decals you can use the `SampleDecal` function, which takes a `DecalData`, `Texture` and `float4` to use as a fallback value outside the projection.

![alt text](https://github.com/Kink3d/kDecals/blob/master/Source/Images/WritingCustomDecalDefinitions05.PNG?raw=true)
_An example of a finished Decal shader._

With both the C# script and shader defined, your **Decal Definition** should now show up in the **Definition** list on a **Scriptable Decal**.