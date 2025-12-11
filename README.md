# Computer-Graphics-Software-Renderer

Introduction

This repository contains two graphics projects developed for exploring real-time rasterization and offline ray tracing techniques:

Software Renderer – A CPU-based rasterizer capable of loading models, processing vertex and fragment data, applying shading, and performing post-processing effects.

Ray Tracer – A physically inspired CPU ray tracer supporting materials, reflections, refractions, shadows, anti-aliasing, and scene composition.

Together, these projects serve as a learning platform for 3D rendering pipelines, shading models, and low-level graphics techniques without relying on GPU APIs like OpenGL or DirectX.

Features
Software Renderer

Full CPU rasterization pipeline (vertex → triangle setup → fragment processing)

Perspective-correct interpolation

Backface culling and frustum clipping

Depth buffering

Shading Models

Flat shading

Gouraud shading

Phong shading

Texture sampling (nearest + bilinear)

Model loading (OBJ)

Post-processing Effects

Grayscale

Invert

Sharpen

Blur

Edge detection

Configurable camera system

Ray Tracer

Recursive ray tracing (reflection, refraction)

Soft shadows (optional, depending on your build)

Material system with:

Lambertian diffuse

Metal/reflective surfaces

Dielectric/glass materials

Emissive surfaces

Anti-aliasing (multi-sample per pixel)

Depth of field (if included)

Transform support per object

Pluggable shapes (Sphere, Plane, etc.)

Installation
Dependencies

Make sure the following libraries are installed or included in the repository:

Dependency	Used In	Notes
SDL3	Both	Handles window creation + keyboard/mouse input
glm	Both	Math library (vectors, matrices, transforms)
C++20 compiler	Both	Required for modern features
Visual Studio 2022	Recommended IDE	Ensures smooth Windows builds
Building the Project (Visual Studio)

Clone the repository

git clone https://github.com/YourRepo/SoftwareRenderer-RayTracer.git
cd SoftwareRenderer-RayTracer


Open the solution

Locate Renderer.sln or the project solution file.

Open it in Visual Studio 2022.

Install dependencies

Ensure SDL3 and glm folders are included in your project or available via vcpkg:

vcpkg install sdl3 glm


In Visual Studio, add the include/library directories in:

Project → Properties → C/C++ → Additional Include Directories
Project → Properties → Linker → Additional Library Directories


Build

Select Debug or Release

Click Build → Build Solution

Usage
Running the Software Renderer

From Visual Studio:

Set SoftwareRenderer as your startup project.

Press F5.

From command line (optional if you export an EXE):

SoftwareRenderer.exe <optional_model_path>

Running the Ray Tracer

From Visual Studio:

Set RayTracer as the startup project.

Press F5.

From command line:

RayTracer.exe <output.png> <samples-per-pixel>


Examples:

RayTracer.exe scene.png 64

Technical Details
Shader Support (Software Renderer)

The software renderer includes a simplified shader pipeline that mimics GPU-style vertex and fragment shaders:

Vertex Shader Capabilities

Model–View–Projection transformations

Normal transformation

Texture coordinate output

Fragment Shader Capabilities

Phong lighting

Texturing

Per-pixel material operations

Post-processing applied after frame render (screen-space)

Lighting Techniques
Gouraud Shading

Per-vertex lighting calculations

Smooth shading via interpolation

Efficient, but less accurate for sharp highlights

Phong Shading

Interpolates normals per pixel

Computes diffuse + specular lighting per fragment

More expensive but more visually realistic

Ray Tracer Material Types

Lambertian
Classic diffuse surface with light scattering.

Metal
Reflective surfaces with adjustable “fuzziness.”

Dielectric (Glass)
Uses Snell’s Law + Schlick approximation for reflection/refraction blends.

Emissive
Allows objects to act as light sources.

Anti-Aliasing

Multi-sample per pixel

Samples jittered within pixel boundaries

Reduces jagged edges and noise via averaging

Visual Showcase

(Add your images here — I’ll format them as Markdown for you once you provide them. Example placeholders below.)

Software Renderer – Gouraud Shading

Software Renderer – Phong Shading

Post-Processing Effects

Ray Tracer – Materials & AA

Attribution

This project uses the following third-party libraries:

SDL3 – Simple DirectMedia Layer

glm – OpenGL Mathematics library

tinyobjloader (if used) – For OBJ loading

Any models or textures should also be credited here.

If any external guides or tutorials inspired parts of the project, credit them as well.

Conclusion

Thank you for checking out this repository!

Both the software renderer and the ray tracer are great starting points for anyone wanting to understand how modern rendering pipelines work under the hood.
Feedback, suggestions, and pull requests are highly encouraged—feel free to explore, break things, and improve the engine!