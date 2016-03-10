# Terrain

Urho3D comes with a heightmap based terrain component: http://urho3d.github.io/documentation/1.5/class_urho3_d_1_1_terrain.html

![](http://i.imgur.com/p5EET8C.jpg)

A terrain consists of parts called patches. These are automatically displayed in a lower resolution when far away.  
This can be seen in wireframe mode:
![](http://i.imgur.com/EpQfBO8.jpg)

The default terrain material uses a so called splatting map to blend between three different textures. The red channel says how much of the first texture should be displayed, the green channel of the second texture and blue the thirds strength.

Creating a terrain:
```C++
Node* terrainNode=scene_->CreateChild("Terrain");   // create a node for the terrain
terrainNode->SetPosition(Vector3(3.0f,-0.4f));      // and change its position
terrain=terrainNode->CreateComponent<Terrain>();
terrain->SetSpacing(Vector3(2,0.5,2));          // the spacing specifies the distance in world units
                                                // between each heigtmap pixel (XZ) or height value (Y)
terrain->SetSmoothing(true);                    // specifies if there should be interpolated vertices
                                                // between heightmap pixels
terrain->SetHeightMap(cache->GetResource<Image>("Textures/HeightMap.png"));
terrain->SetMaterial(cache->GetResource<Material>("Materials/Terrain.xml"));
terrain->SetCastShadows(true);
terrain->SetOccluder(true);    // the heightmap system can automatically mark objects as invisible that are
                               // behind parts of the terrain (like behind a mountain). This improves
                               // the rendering performance.
```

To edit a terrain the heightmap has to be changed, example:
```C++
// moves 10x10 pixel under the camera up by 10%
IntVector2 v=terrain->WorldToHeightMap(cameraNode_->GetWorldPosition());
Image* i=terrain->GetHeightMap();
for(int x=-10;x<10;x++)
    for(int y=-10;y<10;y++)
        i->SetPixel(v.x_+x,v.y_+y,i->GetPixel(v.x_+x,v.y_+y)+Color(0.1,0.1,0.1));
terrain->ApplyHeightMap();  // has to be called to apply the changes
```

To edit the splatting map of a terrain:
```C++
// sets 10x10 pixels under the camera to a relatively dark red (first splatting
// texture mixed a bit with the other two)
IntVector2 v=terrain->WorldToHeightMap(cameraNode_->GetWorldPosition());
// TU_DIFFUSE is defined to be 0, as in "the first texture" which is the splatting
// map in the default terrain
Texture2D* t=(Texture2D*)terrain->GetMaterial()->GetTexture(TU_DIFFUSE);
uint32_t c=Color(1,0.1,0.1).ToUInt();
for(int x=-10;x<10;x++)
    for(int y=-10;y<10;y++)
        t->SetData(0,v.x_+x,v.y_+y,1,1,&c);
terrain->GetMaterial()->SetTexture(TU_DIFFUSE,t);  // apply changes
```
