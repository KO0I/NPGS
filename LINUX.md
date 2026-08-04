# Linux build and run

This port uses CMake plus the project's existing `NPGS/vcpkg.json` manifest.

## Prerequisites

- CMake 3.28 or newer
- Ninja or another CMake generator
- A C++23 compiler
- Vulkan loader/driver packages
- `glslc` from shaderc, or set `GLSLC=/path/to/glslc`
- vcpkg

On Linux, CMake links NPGS against the system Vulkan loader
(`/usr/lib/libvulkan.so`) instead of vcpkg's copy. GLFW needs the system loader's
window-system integration extensions.

## Configure

```sh
cmake -S . -B /tmp/NPGS-vcpkg-build \
  -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=/home/amber/build/vcpkg/scripts/buildsystems/vcpkg.cmake \
  -DVCPKG_TARGET_TRIPLET=x64-linux
```

## Build

```sh
cmake --build /tmp/NPGS-vcpkg-build -- -j1
```

The executable is written to:

```sh
/home/amber/proj/NPGS-linux/NPGS/NPGS
```

## Compile shaders

The CMake build runs the shader compiler automatically. To regenerate shaders
manually, run this from the repository root:

```sh
python3 NPGS/Tools/ShaderCompiler/CompileShaders.py
```

The script writes SPIR-V files into `NPGS/Assets/Shaders`.

## Run

Run from the `NPGS` directory so relative asset paths resolve:

```sh
cd NPGS
./NPGS
```

The app requires a real GLFW-supported display surface and Vulkan WSI support.
In a headless shell it should now exit cleanly after logging the missing display
or surface-extension error.
