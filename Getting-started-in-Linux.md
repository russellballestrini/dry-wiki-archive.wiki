## Compiling Urho3D
To acquire the Urho3D source code you are advised to use a program called Git. Also building Urho3D requires certain packages. Run the following command in a terminal to install these. Add or remove package names as you see fit.
* On Debian-based platforms: ```sudo apt-get install libx11-dev libxrandr-dev libasound2-dev git cmake make```
* On RedHat: ```sudo yum install libX11-devel libXrandr-devel alsa-lib-devel git cmake make```

Now you can clone Urho by navigating to the path you would like the Urho3D folder to be in and running:

```git clone https://github.com/urho3d/Urho3D```

To build Urho3D type and run `cd Urho3D` then `cmake .` which should start a process ending with a line saying
> -- Build files have been written to: ...

Otherwise try to make sense of the error messages. If all went well type `make`, hit enter and Urho3D should start compiling. For more extensive information on the building process see the [documentation](http://urho3d.github.io/documentation/1.5/_building.html).

## Starting a new project
In the meantime we can set up our first project...