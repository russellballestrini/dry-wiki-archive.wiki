[`Materials`](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_material.html) describe how to render geometries and 3D entities. They are loaded on startup using a [`ResourceCache`](https://urho3d.github.io/documentation/HEAD/_resources.html) from the `ResourcePrefixPath` (`Data/` by default ).

For setting up `ResourcePrefixPath` read [Setting up your First Project](https://github.com/urho3d/Urho3D/wiki/First-Project).

Urho3D features three ways to define materials: as an XML file, a JSON file or programmatically.

### Defining materials as a XML file

A basic XML material definition is as follows:

```xml
<material>
    <technique name="Diff.xml" />
    <parameter name="MatDiffColor" value="0.5 0.5 0.5 0.5" />
    <texture unit="diffuse" name="texture.png" />
</material>
```

In this sample code we use the following tags:

* `<technique>` refers to the material’s render technique, which might be shared by other materials.

* `<parameter>` refers to one of the material’s parameters, to be passed to the underlying shader.

* `<texture>` refers to the image bound to this material.
* Other tags can be found inside the [`Materials`](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_material.html) documentation

You can also find more XML materials and techniques in the [Urho3D repository](https://github.com/urho3d/Urho3D/tree/master/bin/Data/Materials) and the [Urho3D forums](https://discourse.urho3d.io/c/showcase/code-exchange/).

### Defining materials as a JSON file

TODO: Read the JSON parsing code and write a basic JSON material.

```json
{
  "techniques" : ["Diff.xml"],
  "textures" : ["texture.png"],
  "shaderParameters" : [
  ],
}
```



### Defining materials programmatically

TODO: Code sample for this.

A ResourceCache may load material manually, by using the [`AddManualResource`](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_resource_cache.html#ae277181563b9fd28edec13c109fc8b98) method
which accepts a pointer to Resource. A [`Material`](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_material.html#details) is a subclass of resource, so we may pass it here too.


### Default Values

Materials (like most things in Urho3D) have default values associated with their parameters. The default values for a material (at least as of September 7, 2019) are

```xml
<?xml version="1.0"?>
<material>
	<technique name="Techniques/NoTexture.xml" quality="0" loddistance="0" />
	<parameter name="UOffset" value="1 0 0 0" />
	<parameter name="VOffset" value="0 1 0 0" />
	<parameter name="MatDiffColor" value="1 1 1 1" />
	<parameter name="MatEmissiveColor" value="0 0 0" />
	<parameter name="MatEnvMapColor" value="1 1 1" />
	<parameter name="MatSpecColor" value="0 0 0 1" />
	<parameter name="Roughness" value="0.5" />
	<parameter name="Metallic" value="0" />
	<cull value="ccw" />
	<shadowcull value="ccw" />
	<fill value="solid" />
	<depthbias constant="0" slopescaled="0" />
	<alphatocoverage enable="false" />
	<lineantialias enable="false" />
	<renderorder value="128" />
	<occlusion enable="true" />
</material>
```

To find values if you have modified the engine or the like, a simple script such as this will work well:
```
// CreateDefaultMaterial.as
void Start()
{
Material@ mat = Material();
mat.Save("DefaultMat.xml");
Print("Saved default material to DefaultMat.xml");
engine.Exit();
}
```

### Further Reading

If you’d like to know how Urho3D loads XML and JSON files, take a look at the [XML Load](https://github.com/urho3d/Urho3D/blob/master/Source/Urho3D/Graphics/Material.cpp#L397) and [JSON Load](https://github.com/urho3d/Urho3D/blob/master/Source/Urho3D/Graphics/Material.cpp#L548) functions.