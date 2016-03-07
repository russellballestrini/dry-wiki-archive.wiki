# Terrain

[Under Construction]

Creating a terrain:
```C++
Node* terrainNode=scene_->CreateChild("Terrain");
terrainNode->SetPosition(Vector3(3.0f,-0.4f));
terrain=terrainNode->CreateComponent<Terrain>();
terrain->SetPatchSize(128);
terrain->SetSpacing(Vector3(2,0.5,2));
terrain->SetSmoothing(true);
terrain->SetHeightMap(cache->GetResource<Image>("Textures/HeightMap.png"));
terrain->SetMaterial(cache->GetResource<Material>("Materials/Terrain.xml"));
terrain->SetCastShadows(true);
terrain->SetOccluder(true);
```

To edit a terrain, the heightmap has to be changed:
```C++
// moves 10x10 pixel under the camera up by 10%
IntVector2 v=terrain->WorldToHeightMap(cameraNode_->GetWorldPosition());
Image* i=terrain->GetHeightMap();
for(int x=-10;x<10;x++)
    for(int y=-10;y<10;y++)
        i->SetPixel(v.x_+x,v.y_+y,i->GetPixel(v.x_+x,v.y_+y)+Color(0.1,0.1,0.1));
terrain->ApplyHeightMap();
```

To edit the splatting map of a terrain:
```C++
// sets 10x10 pixels under the camera to a relatively dark red (first splatting
// texture blended a bit with the other two)
IntVector2 v=terrain->WorldToHeightMap(cameraNode_->GetWorldPosition());
// TU_DIFFUSE is defined to be 0, as in "the first texture" which is the splatting
// map in the default terrain
Texture2D* t=(Texture2D*)terrain->GetMaterial()->GetTexture(TU_DIFFUSE);
uint32_t c=Color(1,0.1,0.1).ToUInt();
for(int x=-10;x<10;x++)
    for(int y=-10;y<10;y++)
        t->SetData(0,v.x_+x,v.y_+y,1,1,&c);
terrain->GetMaterial()->SetTexture(TU_DIFFUSE,t);
```
