If you refer to example, you may see that even simple planes are loaded from mdl files. This approach is quite simple, but it would not work if you are making a procedural levels. Generally a programmer should create a child of scene node; then create StaticModel component, define CustomGeometry object (may require some math, because normals should be calculated in program too); create model; assign it 

```C
//create scene node
Node* node = scene_->CreateChild("Object");
node->SetPosition(Vector3(0.0f, 0.0f, 0.0f));
StaticModel* object = node->CreateComponent<StaticModel>();
CustomGeometry*  _geometry = new CustomGeometry(context_); 
_geometry->BeginGeometry(0, TRIANGLE_LIST);
// tri 1
_geometry->DefineVertex(Vector3(-1, 0, 0));
_geometry->DefineTexCoord(Vector2(0.0, 0.0));
_geometry->DefineVertex(Vector3(1, 0, 0));
_geometry->DefineTexCoord(Vector2(0.0, 1.0));
_geometry->DefineVertex(Vector3(1, 0, 1));
_geometry->DefineTexCoord(Vector2(1.0, 0.0));
// tri 2
_geometry->DefineVertex(Vector3(-1, 0, 0));
_geometry->DefineTexCoord(Vector2(0.0, 1.0));
_geometry->DefineVertex(Vector3(1, 0, 1));
_geometry->DefineTexCoord(Vector2(1.0, 1.0));
_geometry->DefineVertex(Vector3(-1, 0, 1));
_geometry->DefineTexCoord(Vector2(1.0, 0.0));
_geometry->Commit();
_geometry->GetLodGeometry(0,0);
Model* model = new Model(context_);
model->SetGeometry(0, 0, _geometry->GetLodGeometry(0,0));
object->SetModel(model);
```

Source: https://discourse.urho3d.io/t/runtime-geometry-creation/337/4
There is more complex example of how to do it: https://github.com/urho3d/Urho3D/blob/master/Source/Samples/34_DynamicGeometry/DynamicGeometry.cpp (seek for pyramid shape generation)