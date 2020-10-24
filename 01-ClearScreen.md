# Clear Screen Sample

The simplest sample is the **Clear Screen** sample.

![Clear Screen.](images/01-ClearScreen.png)

This example consists of a single [main.cpp] file. This sample uses the [GameFramework] to create a window and receives window messages through [signals].

The sample also uses the `Device` and the `SwapChain` classes from the DX12Lib library to display a clear screen.

## Preamble

First, we'll add a few header files from the [GameFramework] library.

```cpp
#include <GameFramework/GameFramework.h>
#include <GameFramework/Window.h>
```

The [GameFramework.h] header files gives us access to the `GameFramework` singleton class that is used to create the window and to manage the window's message pump.

The [Window.h] header file provides the declarations for the `Window` class that is used to connect callback functions to the main application and for switching to fullscreen mode.

We also need access to a few classes from the DX12Lib.

```cpp
#include <dx12lib/CommandList.h>
#include <dx12lib/CommandQueue.h>
#include <dx12lib/Device.h>
#include <dx12lib/SwapChain.h>
```

The `CommandList` class is used to issue a `ClearTexture` on the swapchain's backbuffer. The `CommandQueue` class is used to get a new `CommandList` that can be used to record new commands and the `CommandQueue` is also required to execute those commands on the GPU. These classes are wrappers for the [ID3D12GraphicsCommandList] and [ID3D12CommandQueue] interfaces respectively.

The `Device` class is a wrapper for a [ID3D12Device] interface and the `SwapChain` class is a wrapper for the [IDXGISwapChain] interface.

All of the classes of the DX12Lib are in the `dx12lib` namesapace. To reduce typing, let's include that namespace.

```cpp
using namespace dx12lib;
```

We'll declare a few callback functions that the `Window` will invoke when the corresponding window message is sent to the window.

```cpp
void OnUpdate( UpdateEventArgs& e );
void OnKeyPressed( KeyEventArgs& e );
void OnWindowResized( ResizeEventArgs& e );
void OnWindowClose( WindowCloseEventArgs& e );
```

We also need a few global objects.

```cpp
std::shared_ptr<Window>    pGameWindow = nullptr;
std::shared_ptr<Device>    pDevice     = nullptr;
std::shared_ptr<SwapChain> pSwapChain  = nullptr;
Logger logger;
```

I already mentioned the `Window`, `Device`, and `SwapChain` classes. The `Logger` class is actually an alias of `std::shared_ptr<spdlog::logger>` (defined in [GameFramework.h]). We'll use the `GameFramework` class to get a named logger that can be used to log messages for the sample.

## wWinMain

The `wWinMain` function is the main entry-point for the Win32 application. The `w` prefix indicates that we want to recevie the command-line arguments as wide-character strings. This is needed to parse wide-character file paths on the command-line.

```cpp
int WINAPI wWinMain( HINSTANCE hInstance, HINSTANCE hPrevInstance, PWSTR lpCmdLine, int nCmdShow )
{
#if defined( _DEBUG )
    // Always enable the Debug layer before doing anything with DX12.
    Device::EnableDebugLayer();
#endif
```

The first thing we need to do (in Debug mode) is to enable the debug layer. This will allow our application to receive error messages from the DirectX 12 runtime if we make a mistake in the application.

> **Note:** Always enable the debug layer *before* you create the device. Enabling the debug layer *after* you create the device will invalidate the device.

```cpp
    int retCode = 0;

    auto& gf = GameFramework::Create( hInstance );
    {
```

The `GameFramework` singleton is created using the `GameFramwork::Create` method. It takes a handle to the instance of the application as its only argument. It uses the instance handle to register the window class.

> **Note:** Using the `GameFramework` library is completely optional, but makes the sample much easier to create since it removes a lot of boiler-plate code and provides a few extra features (like logging and keyboard, mouse, and joystick handling).

```cpp
        // Create a logger for logging messages.
        logger = gf.CreateLogger( "ClearScreen" );
```

We can use the `GameFramework` instance to create a new logger. The logger provided by the `GameFramwork` provides debug logging to a file, console, and the debug output in Visual Studio by default.

> **Note:** The `GameFramework` library includes the [spdlog] header files. Feel free to create your own loggers or just use the `spdlog::(info|warn|error|critical)` log variants to use the default logger.

Creating the [ID3D12Device] object requires only a single line of code:

```cpp
        // Create a GPU device using the default adapter selection.
        pDevice = Device::Create();
```

The `Device::Create` method will create a `Device` object using the first adapter returned from [IDXGIFactory6::EnumAdapterByGpuPreference] using [DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE] as the GPU preference.

> **Note:** You can also use the `Adapter::GetAdapters` method to get a list of all DirectX 12 capable display adapters available on the system.

```cpp
        auto description = pDevice->GetDescription();
        logger->info( L"Device Created: {}", description );
```

The description of the returned `Device` is logged. This will display the name of the GPU that was used to create the device.

```cpp
        // Create a window:
        pGameWindow = gf.CreateWindow( L"Clear Screen", 1920, 1080 );
```

The `GameFramwork` instance is used to create a render window. The name of the window can be used to get a pointer to the window elsewhere in the program and it is also used for the text in the title of the window. 

The initial size of the window is 1080p.

> **Note:** The window will not be automatically shown. The window can be shown using the `Window::Show` method, but this will be done later to ensure that the first resize event is triggered *after* the `SwapChain` is created.



[main.cpp]: https://github.com/jpvanoosten/LearningDirectX12/blob/main/samples/01-ClearScreen/src/main.cpp
[GameFramework]: https://github.com/jpvanoosten/LearningDirectX12/tree/main/GameFramework
[signals]: https://github.com/jpvanoosten/signals
[GameFramework.h]: https://github.com/jpvanoosten/LearningDirectX12/blob/main/GameFramework/inc/GameFramework/GameFramework.h
[ID3D12GraphicsCommandList]: https://docs.microsoft.com/windows/win32/api/d3d12/nn-d3d12-id3d12graphicscommandlist
[ID3D12CommandQueue]: https://docs.microsoft.com/windows/win32/api/d3d12/nn-d3d12-id3d12commandqueue
[ID3D12Device]: https://docs.microsoft.com/windows/win32/api/d3d12/nn-d3d12-id3d12device
[IDXGISwapChain]: https://docs.microsoft.com/windows/win32/api/dxgi/nn-dxgi-idxgiswapchain
[spdlog]: https://github.com/gabime/spdlog
[IDXGIFactory6::EnumAdapterByGpuPreference]: https://docs.microsoft.com/windows/win32/api/dxgi1_6/nf-dxgi1_6-idxgifactory6-enumadapterbygpupreference
[DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE]: https://docs.microsoft.com/windows/win32/api/dxgi1_6/ne-dxgi1_6-dxgi_gpu_preference