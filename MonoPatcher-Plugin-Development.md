# MonoPatcher Plugins

## What they are

MonoPatcher plugins are native 32-bit Windows DLLs that MonoPatcher will load when the game starts.  
They provide an easy way to have your DLLs be loaded into the game's process, and an easy way to make native code available to .NET script mods.

> [!IMPORTANT]
> MonoPatcher plugins will work only if MonoPatcher's `MonoPatcher.asi` file and `wininet.dll` file are present in the game's `Game\Bin` directory.

## How they are installed and used

MonoPatcher plugins are installed by placing their files into the `Game\Bin\MonoPatcher\plugins` directory within the game's installation directory.  
No other set-up is required other than installing MonoPatcher itself.

All files with a file-extension of `.dll` (case insensitively) within the `Game\Bin\MonoPatcher\plugins` directory, and within any directories within that directory (no matter how deeply nested), will be loaded as MonoPatcher plugins.

The order in which plugin DLLs are loaded in is undefined. Rely on it at your own peril.

An end-user targeted guide for installing MonoPatcher plugins is present in this wiki, so you can guide mod users to there, instead of reiterating it yourself.

## How they are implemented

MonoPatcher plugins are simply just 32-bit Windows DLLs, with no additional requirements imposed on them.  
As such, they can be implemented in any language capable of emitting x86 machine code as a Windows DLL file.  
This article will use C++ terminology and examples, but other languages can be used, such as D or Rust. Or even C# with Native AOT!

> [!CAUTION]
> When implementing a MonoPatcher plugin, always be mindful that The Sims 3 is a 32-bit process starved for address-space.  
> Try to use as little memory as possible, even if you fear it might reduce performance: CPUs will continue to get faster, but the game's 32-bit address-space will never get bigger.

> [!IMPORTANT]
> Be wary of the best practices for Windows DLL implementation, particularly regarding the restrictions around what can be done safely in a DLL's entrypoint: https://learn.microsoft.com/windows/win32/dlls/dynamic-link-library-best-practices.

> [!NOTE]
> Also be mindful that as The Sims 3 is an x86 Windows program: calling conventions are significant.  
> C and C++ default to the `__cdecl` calling convention, but during the implementation of a MonoPatcher plugin you may need to use the `__stdcall` calling convention, and you may also be able to improve performance by using the `__fastcall` calling convention.

Of course, MonoPatcher provides more functionality for plugins than simply loading them, refer to the [Plugin API section](#plugin-api) for more information.

## Plugin API

There are a number of symbols that MonoPatcher plugin DLLs can export which MonoPatcher will use at various points, they are described in this section.

All DLL exports for a plugin are optional.
Any reference to a plugin export being called, in this article, is implicitly saying that they will called only if a DLL exports them.

At present, the plugin API is so simple that no header files are provided for the API.
Any structures or typedefs used for the API can be easily defined in your own code.

### InitMonoPatcherPlugin

**Synopsis**: `InitMonoPatcherPlugin` is called by MonoPatcher after all plugins have been loaded to give plugins an opportunity to initialize their own state.  
**Signature**: `__cdecl void InitMonoPatcherPlugin(PluginInitContext* context)`

After MonoPatcher has loaded all the plugins, it will call the `InitMonoPatcherPlugin` export of each plugin in turn.
MonoPatcher will call this export before it calls any other export of a plugin.

As this export is called after every plugin is loaded, it is possible to detect the presence of other plugins via the [Win32 `GetModuleHandleW` API](https://learn.microsoft.com/windows/win32/api/libloaderapi/nf-libloaderapi-getmodulehandlew).

This export is called before the game's Mono script-host is initialized.

The purpose of this export is to give your plugin an opportunity to:
- Initialize any state it may have outside the context of its DLL entrypoint.
- Initialize any state it may have _before_ the Mono script-host has an opportunity to call any functions that your DLL makes available to it.
- Reliably detect the presence of other MonoPatcher plugins.

This export does not currently return anything.

This export receives one argument, which is a pointer to a `PluginInitContext` structure.  
Said structure currently consists of only a byte which specifies what version of the structure it is.  
The structure-version number will be incremented when additional members are added, so that plugins can be backwards-compatible with old versions of MonoPatcher (where possible).

**Example**:
```c++
struct PluginInitContext {
	uint8_t structureVersion;
};

extern "C" {
	__declspec(dllexport) void InitMonoPatcherPlugin(PluginInitContext* context) {
		initializeGlobalPluginState();
	}
}
```

### ICallSetup

**Synopsis**: `ICallSetup` is called by MonoPatcher after the script-host has initialized to give plugins an opportunity to make internal calls available to the Mono runtime.  
**Signature**: `__cdecl void ICallSetup(void (*mono_add_internal_call)(const char* name, const void* method))`

After the game's Mono script-host has initialized, MonoPatcher will call the `ICallSetup` export of each plugin in turn.

The purpose of this export is to give your plugin an opportunity to:
- Make native code available to the game's Mono script-host.

This export does not currently return anything.

This export receives one argument, which is a pointer to the `mono_add_internal_call` function.
Said function is provided by the Mono runtime, and it takes two arguments:
1. A pointer to a null-terminated UTF-8 string which is the fully-qualified name that the internal call will be available as to .NET assemblies.
2. A pointer to the function that the internal call will call. The function should use the `__stdcall` calling convention.

Please refer to the [Mono internal calls section](#mono-internal-calls) for more information regarding internal calls.

**Example**:
```c++
__stdcall int getDLLVersion() {
	return 1;
}

typedef void (*mono_add_internal_call)(const char* name, const void* method);

extern "C" {
	__declspec(dllexport) void ICallSetup(mono_add_internal_call addInternalCall) {
		addInternalCall("ExampleModNamespace.ExampleClass::GetDLLVersion", reinterpret_cast<void*>(&getDLLVersion));
	}
}
```

## Mono internal calls

The Sims 3 uses a very very old version of the Mono runtime to execute the .NET assemblies that make up script mods.

The Mono runtime permits .NET assemblies to call native code through Mono internal calls.

Two parts comprise Mono internal calls:
1. A native function registered with the Mono runtime via a call to the `mono_add_internal_call` function.
2. An `extern` declaration, in a .NET class, adorned by an attribute describing what kind of internal call it is.

The documentation for Mono is impressively sparse, and it's unclear what calling convention the native code for an internal call should use.  
The runtime seems to be able to handle either `__stdcall` or `__cdecl` internal calls transparently.  
Default to using `__stdcall` as that will allow either internal calls or P/Invoke to be used.

### The two types of internal calls

As hinted to in the previous section, there are multiple kinds of Mono internal calls.  
They are: internal calls and P/Invoke calls.

Internal calls are unmarshalled, and have very low overhead.  
P/Invoke calls are marshalled, and have high overhead, but are marginally more convenient in some cases.

It is recommended that you use internal calls instead of P/Invoke calls, because the game's Mono runtime does not need any assistance in having more overhead than it already has!  
For small functions, the overhead of P/Invoke can be so severe that it becomes slower than managed code, see https://forcedtoadmin.blogspot.com/2014/04/mono-unmanaged-calls-performance.html for example benchmarks.

`extern` declarations are declared as internal calls via the `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.InternalCall)]` attribute.  
P/Invoke calls are declared via the `[System.Runtime.InteropServices.DllImport("NameOfDLL.dll")]` attribute.

The main difference between internal calls and P/Invoke calls, for general usage, is that as internal calls are unmarshalled your native code will need to receive strings as `MonoString*`s and arrays as `MonoArray*`s instead of bare pointers.

### Using internal calls

To use internal calls, you should first decide what name to give it on the .NET-side, as internals calls are identified by the name of their .NET method, its parent class, and the class's parent namespace.

Next declare the signature of the .NET method:

```csharp
namespace ExampleNamespace {
	public static class ExampleClass {
		[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.InternalCall)]
		public static extern int FastInternalCall(string text, uint value, ref uint result);

		[System.Runtime.InteropServices.DllImport("ExamplePlugin.dll", CharSet = System.Runtime.InteropServices.CharSet.Unicode)]
		public static extern int SlowPInvokeCall(string text, uint value, ref uint result);
	}
}
```

Then, define the function in native code, and register it via a call to `mono_add_internal_call`, which you can receive a pointer to via the `ICallSetup` export of your MonoPatcher plugin.

```c++
struct MonoObject {
	void* vtable;
	void* monitor;
};

struct MonoString {
	MonoObject* object;
	int32_t length;
	wchar_t chars[1];
};

__stdcall int32_t fastInternalCall(MonoString* text, uint32_t value, uint32_t* result) {
	*result = text->length + value;
	return 0;
}

__stdcall int32_t slowPInvokeCall(wchar_t* text, uint32_t value, uint32_t* result) {
	*result = wcslen(text) + value;
	return 0;
}

typedef void (*mono_add_internal_call)(const char* name, const void* method);

extern "C" {
	__declspec(dllexport) void ICallSetup(mono_add_internal_call addInternalCall) {
		addInternalCall("ExampleNamespace.ExampleClass::FastInternalCall", reinterpret_cast<void*>(&fastInternalCall));
		addInternalCall("ExampleNamespace.ExampleClass::SlowPInvokeCall", reinterpret_cast<void*>(&slowPInvokeCall));
	}
}
```

For Mono definitions, see the Mono source code: https://github.com/mono/mono/blob/97512982957dd59e98473df4de5d023831076ac8/mono/metadata/object.h#L26-L50

See the source-code of Mono for more information about internal calls:
https://github.com/mono/mono/blob/0f53e9e151d92944cacab3e24ac359410c606df6/mono/metadata/icall.c#L8669-L8705  
This documentation is intended for Mono implementers, but is still useful for implementing internal calls: https://github.com/mono/mono/blob/main/docs/internal-calls

As described in https://github.com/mono/mono/blob/0f53e9e151d92944cacab3e24ac359410c606df6/mono/metadata/icall.c#L8669-L8705, it is possible to overload internal calls by specifying the argument types in the name passed to `mono_add_internal_call`.

## Example

Here is a self-contained example of a Sims 3 mod that uses a MonoPatcher plugin to show a Windows message box just before the game's main-menu opens.

### The C# side

```csharp
using MonoPatcherLib;
using System;
using System.Runtime.CompilerServices;

namespace ExampleMod {
	public static class NativeCode {
		public const uint MB_YESNO = 4;

		[MethodImpl(MethodImplOptions.InternalCall)]
		public static extern int ShowMessageBox(string title, string text, uint buttons);
	}

	[Plugin()]
	public sealed class MonoPatcherPlugin {
		public MonoPatcherPlugin () {
			// Calling internal calls when `MonoPatcher.asi` is not installed
			// can cause the game to crash so be sure to check `MonoPatcher.InitializationType`.
			if (MonoPatcher.InitializationType != MonoPatcher.InitializationTypes.CPP) {
				return;
			}

			Sims3.SimIFace.World.sOnStartupAppEventHandler += OnAppStartup;
		}

		public static void OnAppStartup (object sender, EventArgs eventArgs) {
			NativeCode.ShowMessageBox("Example mod", "Hello, World!", NativeCode.MB_YESNO);
		}
	}
}
```

### The C++ side

```c++
#include <stdint.h>

#pragma comment(lib, "User32.lib")

#define DLL_PROCESS_ATTACH 1

extern "C" {
	__stdcall uint32_t DisableThreadLibraryCalls(void* hModule);

	__stdcall uint32_t DLLMain(void* hinstDLL, uint32_t fdwReason, void* lpvReserved) {
		switch (fdwReason) {
		case DLL_PROCESS_ATTACH:
			DisableThreadLibraryCalls(hinstDLL);
			break;
		default:
			break;
		}

		return true;
	}
}

struct PluginInitContext {
	uint8_t structureVersion;
};

extern "C" {
	__declspec(dllexport) void InitMonoPatcherPlugin(PluginInitContext* context) {
		// We could initialize any global state here, if we needed to.
	}
}

struct MonoObject {
	void* vtable;
	void* monitor;
};

struct MonoString {
	MonoObject* object;
	int32_t length;
	wchar_t chars[1];
};

extern "C" {
	__stdcall int MessageBoxW(void* hWnd, const wchar_t* lpText, const wchar_t* lpCaption, uint32_t uType);
}

__stdcall int32_t showMessageBox(MonoString* title, MonoString* text, uint32_t buttons) {
	return MessageBoxW(nullptr, text->chars, title->chars, buttons);
}

typedef void (*mono_add_internal_call)(const char* name, const void* method);

extern "C" {
	__declspec(dllexport) void ICallSetup(mono_add_internal_call addInternalCall) {
		addInternalCall("ExampleMod.NativeCode::ShowMessageBox", reinterpret_cast<void*>(&showMessageBox));
	}
}

```

This code can be compiled and linked via clang-cl, in an "x64_x86 Cross Tools Command Prompt for VS 2022" with the following command:
```batch
clang-cl /O2 /Gw /MD /LD /Zi /oExamplePlugin -m32 plugin.cpp
```

## General advice

This section contains general advice unspecific to MonoPatcher plugins.

### Make your plugin open source

It's a big ask to have people trust that your opaque DLL isn't malicious—consider making your DLL open source, so that others can verify that it's not malicious.
They may even offer improvements to your code.

If the likes of a GitHub repo seem like too much effort, even just chucking the source files into the mod's download will do the job.

### Compile your code with optimizations enabled

Don't slow down the player's game for no reason by not enabling compiler optimizations.

Lookup the documentation for your compiler and enable code optimizations.
For example, for MSVC and clang-cl: https://learn.microsoft.com/cpp/build/reference/o-options-optimize-code?view=msvc-170

### Include debug information with your DLL

Even if your code is infallible, it may interact adversely with other DLLs and thus cause the game to crash.
It's infinitely easier to debug crashes when the DLL causing the crash has debug information available.

Please distribute PDB files with your plugins. 

When linking your code with MSVC's `link` or clang's `lld-link`, the `/debug:full /opt:ref` command-line arguments can be used to generate a PDB file without increasing the size of the DLL file.

### Consider using clang or gcc instead of MSVC

By default Visual Studio will use Microsoft's MSVC to compile C and C++ code.
Consider using clang, or gcc with MinGW, instead.

Not only do clang and gcc generate faster code than MSVC, they typically generate smaller DLLs files than MSVC's linker.

Visual Studio has built-in support for clang: https://learn.microsoft.com/cpp/build/clang-support-msbuild?view=msvc-170

### Use DisableThreadLibraryCalls in your DLL's entrypoint

By default, when a thread is created Windows will send a notification of this to every loaded DLL's entrypoint, unless a DLL has opted out by calling [`DisableThreadLibraryCalls`](https://learn.microsoft.com/windows/win32/api/libloaderapi/nf-libloaderapi-disablethreadlibrarycalls).

If you can, call `DisableThreadLibraryCalls` in your DLL's entrypoint to avoid the slowdown of thread creation when many MonoPatcher plugins are installed.

### Be aware of Windows' allocation granularity

Windows allocates virtual memory at a granularity of 64KB, this means any memory allocations performed via `VirtualAlloc`, or by mapping a view of file into memory, will be rounded up to a multiple 64KB.

If you are unaware of this, you can easily waste 93.75% of the address-space that you allocate, such as by allocating a page at a time via `VirtualAlloc`.

Note that as DLL files are mapped into memory, each DLL file will occupy at least 64KB of memory in the process.  
So, if you've made multiple mods that use MonoPatcher plugins, consider merging their DLLs into one if it would result in less address-space wastage.

### Use small thread stacks

When creating a thread via `CreateThread`, the default size for the thread's stack is the same as the executable's stack, which is 1MB.
This is most likely far more memory than is needed for the thread's stack, so consider using a smaller stack size, like 128KB, to conserve address space.

### Using more than 4GB of memory

Whilst 32-bit processes can use at most 4GB of address-space, they can use more than 4GB of physical memory via the Win32 "Address Windowing Extensions" API: https://learn.microsoft.com/windows/win32/memory/address-windowing-extensions

This may be useful if you have lots of data to reside in memory that needs to be accessed only periodically, where files would be inconvenient or infeasible.

### C# can use pointers

Within an `unsafe` block, C# can use pointers to read and write from and to memory just as well as C can.  
You can easily share pointers to data between your managed script code and your native code without performance penalty on the .NET-side.

https://learn.microsoft.com/dotnet/csharp/language-reference/unsafe-code
