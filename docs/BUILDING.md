# Building from source

## Tools and dependencies

- Visual Studio 2022 with MSVC v143 C++ tools and a Windows SDK.
- .NET Framework 4.8 targeting pack.
- Your own installation of The Coin Game and MelonLoader 0.7.3.
- [Khronos OpenXR SDK](https://github.com/KhronosGroup/OpenXR-SDK), including
  an x64 Release build of openxr_loader.lib. The packaged loader is 1.1.63.0.
- Unity 2022.3.62f3 plugin API headers from an appropriate Unity installation.

No proprietary game assemblies or Unity plugin headers are distributed here.

## Configure paths

Copy `Build.Local.props.example` to `Build.Local.props` at the repository root.
Edit the four paths to match your machine. The local file is ignored by Git.
`TheCoinGameDir` supplies MelonLoader and Unity reference assemblies;
`OpenXRSdkDir` supplies the include directory; `OpenXRLoaderLibDir` supplies
openxr_loader.lib; `UnityPluginApiDir` supplies IUnity*.h.

## Compile

Open `TheCoinGameVR.sln`, select **Release | x64**, and build. Alternatively,
use a Visual Studio developer command prompt:

```bat
msbuild TheCoinGameVR.sln /t:Build /p:Configuration=Release /p:Platform=x64 /m
```

The solution maps the managed project to Any CPU and the native project to x64.
The existing MSB3270 warning about the x64 MelonLoader reference is known;
the game itself runs x64. This publication copy preserves that tested mapping.

Outputs:
- `TheCoinGameVR/bin/Release/TheCoinGameVR.dll`
- `x64/Release/TCGVR_OpenXR.dll`

Builds leave the installed game files alone. Back up your installed mod DLLs before testing a new build.

## Motion Controls v1.2.3 release verification

The published Windows x64 ZIP uses the tested binaries from the Steam installation of The Coin Game 1.0.11, with Unity 2022.3.62f3 Mono and MelonLoader 0.7.3. The managed DLL retains its upstream MelonLoader version label, v0.0.89. The package version is v1.2.3.

| Released file | SHA-256 |
| --- | --- |
| Mods/TheCoinGameVR.dll | 3347287BABA02773FFC6954E6558106BBE1A5B1EA37F1FC85B182169CC8E4007 |
| TCGVR_OpenXR.dll | 1A602479258DA48BD4CC942B79046B53578672E5C4F4F7787F29D2AB813E3491 |
| openxr_loader.dll | 38E5CFB963BE667E4E51D830CF93FA53326CE0710B6BD5C1BC63985BF0AFD0F0 |

A clean Release x64 rebuild in the development directory produced a byte-identical managed DLL. The rebuilt native DLL has the same size as the published bridge and identical executable code, data, unwind tables, resources, and relocations. The differing bytes were confined to PE timestamps and the CodeView PDB GUID. An independent build path, compiler or SDK version may also affect output hashes.

The OpenXR loader is the packaged Khronos dependency (1.1.63.0). The solution builds the mod and bridge using an existing OpenXR SDK build. Obtain the loader from the corresponding SDK build when assembling a new test package.

After rebuilding, check stereo rendering, head and hand tracking, movement and turning, menu navigation, watch text, and the arcade and vehicle controls in the headset.
