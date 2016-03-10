Urho3D has a special models called [Skybox](http://urho3d.github.io/documentation/1.5/class_urho3_d_1_1_skybox.html). These objects are rendered behind normal models and are used to create backgrounds. They are also moved with the camera so that they appear to be not moving.

![](http://i.imgur.com/p5EET8C.jpg)

Loading a model as a Skybox:
```C++
skyNode=scene_->CreateChild("Sky");
Skybox* skybox=skyNode->CreateComponent<Skybox>();
skybox->SetModel(cache->GetResource<Model>("Models/Box.mdl"));
skybox->SetMaterial(cache->GetResource<Material>("Materials/Skybox.xml"));
```