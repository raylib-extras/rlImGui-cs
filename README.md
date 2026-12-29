# rlImGui-cs (raylib cs 7.0 compatible version)
<img align="left" src="https://github.com/raysan5/raylib/raw/master/logo/raylib_logo_animation.gif" width="64">
A Raylib-cs integration with DearImGui

rlImgui-cs provides a backend for [Dear ImGui](https://github.com/ocornut/imgui) using [Raylib](https://www.raylib.com/) for C# using https://github.com/HexaEngine/Hexa.NET.ImGui

# Building
rlImGui-cs is is a shared library that uses raylib-cs and Hexa.NET.ImGui

# Dependencies
This library is dependent on two other packages.

Raylib-cs (v 7.0.0)
Hexa.NET.ImGui (v 2.2.9, Dear ImGui 1.92.2b)

# Setup

Using rlImGui in your code is very easy. Once you have included the library, or source files for rlImGui and ImGui in your project, simply do the following.
```
using Raylib_cs;
using rlImGui_cs;
using Hexa.NET.ImGui;


// before your game loop
rlImGui.Setup(true);	// sets up ImGui with ether a dark or light default theme

// inside your game loop, between BeginDrawing() and EndDrawing()
rlImGui.Begin();			// starts the ImGui content mode. Make all ImGui calls after this

rlImGui.End();			// ends the ImGui content mode. Make all ImGui calls before this

// after your game loop is over, before you close the window

rlImGui.Shutdown();		// cleans up ImGui
```

# Updating from ImGui.NET
Older versions of rlImGui-cs used ImGui.NET. To update existing code:

* Replace the `ImGui.NET` package with `Hexa.NET.ImGui`, and `using ImGuiNET;` with `using Hexa.NET.ImGui;`
* Some enum values are named differently, such as `ImGuiKey.Key0` instead of `ImGuiKey._0`
* `ImGui.PushFont` now needs a size, `ImGui.PushFont(font, 16);`
* `rlImGui.ReloadFonts()` is no longer needed. ImGui now creates font glyphs on demand, and rlImGui updates the font texture automatically.
* Font data passed to `AddFontFromMemoryTTF` must stay in memory for as long as the font is used, don't pass a temporary managed buffer.
* Adding fonts must be done in an `unsafe` context.
* To pass a raylib texture directly to an ImGui function, use `rlImGui.GetTextureRef(texture)`
* The native ImGui library has asserts enabled, so mistakes such as a missing `ImGui.End()` will stop the program. `ImGui.End()` and `ImGui.EndChild()` must always be called, even when `Begin` or `BeginChild` returns false.

# Examples
There are two example programs in the examples folder.

## Simple
This is the most simple use of ImGui in raylib, it just shows the ImGui demo window.
![image](https://user-images.githubusercontent.com/322174/136596910-da1b60ae-4a39-48f0-ae84-f568bc396870.png)


## Editor
This is a more complex example of ImGui, showing how to use raylib 2d and 3d cameras to draw into ImGui windows using render textures.
![image](https://user-images.githubusercontent.com/322174/136596949-033ffe0a-2476-4030-988a-5bf5b6e2ade7.png)


# Images
Raylib textures can be drawn in ImGui using the following functions
```
rlImGui.Image(Texture2D image);
rlImGui.ImageSize(Texture2D image, int width, int height);
rlImGui.ImageRect(Texture2D image, int destWidth, int destHeight, Rectangle sourceRect);
rlImGui.ImageRenderTexture(RenderTexture2D image);
```
## Image Buttons
```
rlImGui.ImageButton(System.String name, Texture2D image);
rlImGui.ImageButtonSize(System.String name, Texture2D image, Vector2 size);
```
