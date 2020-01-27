Urho3D uses the model component [``Skybox``](http://urho3d.github.io/documentation/1.5/class_urho3_d_1_1_skybox.html) to add backgrounds to a scene. It renders behind other models and moves with the camera to appear static.

![](http://i.imgur.com/p5EET8C.jpg)

To load a model as a Skybox:
```C++
skyNode=scene_->CreateChild("Sky");
Skybox* skybox=skyNode->CreateComponent<Skybox>();
skybox->SetModel(cache->GetResource<Model>("Models/Box.mdl"));
skybox->SetMaterial(cache->GetResource<Material>("Materials/Skybox.xml"));
```