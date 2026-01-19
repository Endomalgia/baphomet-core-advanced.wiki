# GFX
GFX manages functions which open windows, draw visual elements, and manage certain assets using [stb_image](https://github.com/nothings/stb). It's functions are contained within the [gfx.c](https://github.com/Endomalgia/baphomet-core-advanced/blob/main/include/baphomet/gfx.c) and [gfx.h](https://github.com/Endomalgia/baphomet-core-advanced/blob/main/include/baphomet/gfx.h) files. In addition to STB, the [cglm](https://github.com/recp/cglm) library was used heavily and many features would have been impossible without the help of the very lovely [learnopengl.com](https://learnopengl.com/).
### Window Management
`GLFWwindow* gfxQuickWindowCreate(int width, int height, const char* title)`<br>
`GLFWwindow* gfxGetActiveWindow()`
### Draw Commands
`void gfxDrawClear(float r, float g, float b, float a)`<br>
`void gfxDrawMesh(GFXmesh* mesh)`<br>
`void gfxSetTexture(GFXtexture* texture)`<br>
`void gfxDrawTexture2D(GFXtexture* texture, float x, float y, float scale)`<br>
`void gfxDrawTexture2DExt(GFXtexture* texture, float x, float y, float depth, float rot, float sx, float sy)`<br>
`void gfxDrawText(GFXfont* font, char* text, float x, float y)`
### Camera Commands
`void gfxCameraSetViewLookat(GFXcamera* camera, vec3 from, vec3 to)`<br>
`void gfxCameraSetViewAero(GFXcamera* camera, float x, float y, float z, float yaw, float pitch, float roll)`<br>
`void gfxCameraSetViewGimb(GFXcamera* camera, float x, float y, float z, float s, float p, float d, float f)`<br>
`void gfxCameraSetProjectionOrtho(GFXcamera* camera, float left, float right, float bottom, float top, float near, float far)`<br>
`void gfxCameraSetProjectionPersp(GFXcamera* camera, float fov, float aspect, float near, float far)`<br>
`GFXcamera gfxCreateCamera()`<br>
`void gfxApplyCamera(GFXcamera* camera)`<br>
`GFXcamera* gfxGetCamera()`<br>
`void gfxSetCamera(GFXcamera* camera)`<br>

etc.... page wip