![](http://urho3d.github.io/assets/images/logo-big.jpg)

# Introduction
Welcome to the **Urho3D** wiki!  
This is the official community effort in an attempt to provide a solid, expanding knowledge base to get you started and keep you going with the Urho3D game engine. There is still a lot to be done so please share your wisdom.

[Wishlist/Ideas](Wishlist/Ideas) Put stuff you would like to see here!  
[Libraries](Libraries) that extend Urho3D.  

***

## Getting started
### Linux
To acquire the Urho3D source code you are advised to use a program called Git. Also building Urho3D requires certain packages and you'll need an IDE to write your code in. In this example we're using QtCreator as an IDE on the assumption you will be writing C++ code. Run the following command in a terminal to install all that. Add or remove package names as you see fit.
* On Debian-based platforms: ```sudo apt-get install libx11-dev libxrandr-dev libasound2-dev git cmake make qtcreator```
* On RedHat: ```sudo yum install libX11-devel libXrandr-devel alsa-lib-devel git cmake make qtcreator```

Now you can clone Urho by navigating to the path you would like the Urho3D folder to be in and running:

```git clone https://github.com/urho3d/Urho3D```

To build Urho3D type and run `cd Urho3D` then `cmake .` which should start a process ending with a line saying
> -- Build files have been written to: ...

If this is not the case, try to make sense of the error messages. Otherwise type `make`, hit enter and Urho3D should start compiling. For more extensive information on the building process see the [documentation](http://urho3d.github.io/documentation/1.5/_building.html).

In the meantime we can set up our first project folder... [to be continued]

## Tutorials

## HowTos

[Manually draw something on a texture/image](How to manually draw stuff on a texture/image?)  
[How to fix a fast object not colliding with things?](How to fix a fast object not colliding with things?)  
[Manually controlling bones](How to manually control bones)  

## References

[Events](Events)