# Baphomet v0.2
Baphomet is a simple & very barebones WIP C game engine with a general design based on how it feels to work with GameMaker Studio 2. For aesthetic flair (and partially to differentiate them from objects in OOP) objects are referred to as sinners who have particular 'events' (a sort of method) which are managed by an event manager, in this case referred  to as the 'ring system' (because sinners are kept on/in the ring(s) of hell in dante's inferno, eh?, its not a perfect analogy). These events are: <br><br>
**CREATE**  &emsp;&emsp;
Called immediately as the sinner is added to the ring<br>
**STEP**  &emsp;&emsp;&emsp;&nbsp;
Called every game loop while the sinner is on the ring<br>
**DRAW**  &emsp;&emsp;&ensp;&nbsp;
Called immediately following the step event after the screen has been cleared<br>
**ERASE**  &emsp;&emsp;&nbsp;
Called.... actually I don't remember what this one is for<br>
**DESTROY**  &emsp;
Called on sinner deletion/removal from the ring<br>

Each sinner also possesses a small packet of information in the form of a struct which is passed to each event method as it is called. Further information and a brief tutorial for their use will be available [here].
## Functions
There are several files in the base directory of baphomet which provide convenience functions & data structures for doing things like generating audio and drawing meshes. The individual documentation for these is (going to probably be) listed below.

[GFX](https://github.com/Endomalgia/baphomet-core-advanced/wiki/GFX)
General functions related to graphics and managing GLFW / OpenGL <br>
[AUD]
General functions related to audio and managing PortAudio <br>
[RING]
General functions related to managing the ring system <br>
[UTIL]
General miscellaneous 'utility' functions <br><br>
[ringpop](https://github.com/Endomalgia/ringpop)
An asset management system. Additional information exists in its own repo
