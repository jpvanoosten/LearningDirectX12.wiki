# Learning DirectX 12

This is the GitHub repository for the Learning DirectX 12 tutorial series on 3dgep.com:
1. [Initialize DirectX 12](https://www.3dgep.com/learning-directx-12-1/)
2. [Rendering a Cube](https://www.3dgep.com/learning-directx-12-2/)
3. [Building a DirectX 12 Framework](https://www.3dgep.com/learning-directx-12-3/)
4. [Loading Textures and Generating Mipmaps](https://www.3dgep.com/learning-directx-12-4/)

## Motivation

During the process of writing the tutorial series, I also created the DX12Lib in an attempt to simplify working with DirectX 12. The DX12Lib library is written for people just starting out with DirectX 12. I'm a teacher at a games education in Breda, The Netherlands ([www.buas.nl](https://www.buas.nl/en)) and I primarily teach graphics programming to our 2nd year Bachelor students. DX12Lib was written to help them get started building their game engines using DirectX 12. Ideally, they will use this library as a starting point for their own graphics engines while learning how to work with DirectX 12 and eventually make their own graphics libraries that are better than mine!

With this target audience in mind, DX12Lib was made to be easy to use. Making something easy to use usually means sacrificing performance. For example, instead of using raw pointers, I made the choice to use smart-pointers (ComPtr, shared_ptr and unique_pointer) so that my student's don't have to remember to delete their class instances resulting in memory leaks or unreleased GPU resources.

## Dependencies

This project uses several 3rd party open source libraries:
1. [DirectXTex texture processing library](https://github.com/microsoft/DirectXTex)
2. [Dear ImGui - Immediate Mode GUI](https://github.com/ocornut/imgui)
3. [Open Asset Import Library (Assimp)](https://www.assimp.org/) ([Assimp on GitHub](https://github.com/assimp/assimp))
4. [Gainput](http://gainput.johanneskuhlmann.de/) ([Gainput on GitHub](https://github.com/jkuhlmann/gainput))
5. [spdlog](https://github.com/gabime/spdlog)
6. [signals](https://github.com/jpvanoosten/signals)

## Samples

I created a few examples to help new users get started with DX12Lib.

### 01-ClearScreen

This is the "Hello World" example for DX12Lib. It's the minimal example I could think of that shows how to get started using DX12Lib.

![Clear Screen Sample.](https://github.com/jpvanoosten/LearningDirectX12/blob/main/Docs/Images/01-ClearScreen.png?raw=true)

### 02-Cube

This example shows how to load index and vertex geometry and setup root signatures, and pipeline state objects. It also shows how to use a constant buffer to rotate the cube and position the camera.

![Cube Sample.](https://github.com/jpvanoosten/LearningDirectX12/blob/main/Docs/Images/02-Cube.png?raw=true)
 
### 03-Textures

This example shows how to work with textures and renders a more complex scene with multiple textured and untextured geometry. It also provides a pixel shader that uses the standard Phong shading model for point, and spot lights.

It also shows how to work with multi-sample render targets to perform Multi-Sample Anti-Aliasing (MSAA).

![Textures Sample.](https://github.com/jpvanoosten/LearningDirectX12/blob/main/Docs/Images/03-Textures.png?raw=true)

### 04-HDR

This example loads an High-Dynamic Range (HDR) panorama and converts it into a cubemap to be used as a skybox in the scene. This examples uses an HDR render target and performs Tonemapping on the HDR render target to display the HDR image on screen (using an SDR swap-chain).

![HDR Sample.](https://github.com/jpvanoosten/LearningDirectX12/blob/main/Docs/Images/04-HDR.png?raw=true)


