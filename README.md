# Computer Graphics Project: Texture Mapping

## Overview
This project is a C++ application for viewing 3D meshes and performing texture mapping and painting operations. It utilizes OpenGL for rendering and ImGui for the user interface. The application allows users to select faces on a mesh, create patches, map textures to those patches, and paint textures onto the mesh.

## Flow Chart
![Flow Chart](assets\01_application_flow.svg)

## The Main Application Class Diagram
![Application Class Diagram](assets\02_class_diagram.svg)

## Graphics Related Class Diagram
![Application Class Diagram](assets\03_graphics_hierarchy.svg)

## Features
- **3D Mesh Viewing:** Load and view OBJ models (Default: Armadillo).
- **Camera Controls:** Navigate the scene using WASD keys and mouse interactions (First-person and Orbit modes).
- **Face Picking:** Select individual faces or regions on the mesh.
- **Texture Mapping:** Map selected textures onto created patches of the mesh.
- **Texture Painting:** Paint textures directly onto the mesh surface.
- **Gallery & Styling:** Save and load texture configurations ("Styles").
- **Parameterization View:** View the parameterization of the selected patch in a separate "Convex Window".

## Dependencies
- **OpenGL (GLEW):** For core graphics rendering.
- **GLFW:** For window creation and input handling.
- **ImGui:** For the graphical user interface.
- **OpenMesh:** For efficient mesh data structure and manipulation.
- **Eigen:** For linear algebra operations.
- **GLM:** For OpenGL mathematics.
- **stb_image:** For loading image textures.

## Building the Project
The project includes a Visual Studio solution file (`cg-gui.sln`).
1. Open `cg-gui.sln` in Visual Studio (likely Visual Studio 2022).
2. Ensure the build configuration is set correctly (e.g., Release/Debug, x64).
3. Build the solution.

## Controls

### Camera & Movement
- **W / S:** Move Forward / Backward (Zoom if Alt is not pressed).
- **A / D:** Move Left / Right (Pan).
- **Q / E:** Move Down / Up.
- **Alt + W/S:** Rotate Camera Vertically.
- **Alt + A/D:** Rotate Camera Horizontally.
- **Right Mouse Button + Drag:** Rotate Camera (Orbit).
- **Middle Mouse Button + Drag:** Pan Camera.
- **Scroll Wheel:** Zoom In/Out.

### Selection & Editing
- **Left Click:** Select a face on the mesh.
- **Shift + Left Click:** Add faces to the current selection.
- **Ctrl + A:** Select all faces and apply texture mapping/painting.
- **Enter:** Save the current painted texture.
- **Backspace:** Clear saved texture data.

### GUI Panels
The ImGui interface provides tabs for different modes:
- **Gallery:** Manage and apply saved styles (texture configurations). Import/Export styles.
- **Face Picker:** Configure selection range/sensitivity.
- **Texture Edit:** Select textures, apply transformations (Translate, Rotate, Scale), and save styles to the gallery.

## Directory Structure
- `src/`: Source code files.
- `include/`: Header files for dependencies.
- `res/`: Resources (Models, Textures).
- `dll/`: Dynamic Link Libraries.
