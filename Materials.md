Materials describe how to render geometries and 3D entities. [A separate class is used to handle materials.](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_material.html) Materials are loaded on startup, using a [Resource cache](https://urho3d.github.io/documentation/HEAD/_resources.html), from the folder which is defined in engine parameter ResourcePrefixPath ( see [First Project](https://github.com/urho3d/Urho3D/wiki/First-Project), it is commonly a Data/ folder in your build folder).

There are two ways to define materials: in XML file or manually.

### Define material in XML file.

As seen from examples, which are shipped with engine (taking a Stone material), material definition may include such files:

- a common file **Data\Materials\Stone.xml**
- texture **Data\Textures\StoneNormal.dds** and **Data\Textures\StoneDiffuse.dds**
- A material uses render techniques, which are common for many other materials (here we have **CoreData\Techniques\Diff.xml** and **CoreData\Techniques\DiffNormal.xml**)

### Define material manually

A ResourceCache may load material manually, by using [AddManualResource method](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_resource_cache.html#ae277181563b9fd28edec13c109fc8b98)
which accepts a pointer to Resource. A [Material](https://urho3d.github.io/documentation/HEAD/class_urho3_d_1_1_material.html#details) is a subclass of resource, so we may pass it here too.