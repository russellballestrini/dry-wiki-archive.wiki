# Urho3D Wishlist

Features and other ideas for Urho and/or libraries/modules for Urho. Often it's not easy to say if something should be an Urho feature or a separate library, so just put all things you would like in that direction here. Also add things you are working on and that are going to be or could be turned into an easily integratable library. Ideas on how to do such systems are welcome as well.   

There could be separate pages if the sections get to long. Also demand lists like "I need X to be able to do Y, Z and W and currently there's nothing that fulfills that".

### efficient vegetation or similar geometry

Ogre has [PagedGeometry](http://www.ogre3d.org/tikiwiki/tiki-index.php?page=PagedGeometry+Engine).

### weather system with a day night system, clouds and effects

There's [ProcSky](http://urho3d.prophpbb.com/topic1207.html) for Urho.  
Ogre has [SkyX](http://www.ogre3d.org/tikiwiki/tiki-index.php?page=SkyX). 

### water with nice effects for over and under Water

Ogre has [Hydrax](http://www.ogre3d.org/tikiwiki/Hydrax).

### voxel geometry

This is editable terrain with caves and overhangs, like Space Engineers or TUG have.  
Could be done with marching cubes to be smooth-ish. It could also be based on blocks like Minecraft or FortressCraft. These two approaches could potentially share a lot of the code.

### better and easier GUI system

Urho has a GUI system but several people want/need a better one.  
Being worked on.

### Physical Based Rendering (PBR)

Being worked on it seems: http://urho3d.prophpbb.com/post10907.html  
Works on DirectX 9 and 11 with both deferred and forward rendering, OpenGL/GLES only works on Forward rendering currently.
Image Based Lighting also works on all render paths and Area Lights are in development.

### Screen Space Reflections (SSR)

Could be used for reflective surfaces like mirror or any kind of reflective surface like metal, wet floor, water, ...  
http://casual-effects.blogspot.de/2014/08/screen-space-ray-tracing.html  
Paper: http://www.frostbite.com/2015/08/stochastic-screen-space-reflections/  
Video: http://www.frostbite.com/wp-content/uploads/2015/08/Stochastic-Screen-Space-Reflections.mp4  

### Encrypted Ressources

There is a demand for some kind of ressource encryption: http://urho3d.prophpbb.com/topic1815.html  
I think Ogre can use encrypted ZIP-archives to load ressources.