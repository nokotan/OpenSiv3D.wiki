## Quick Links

- [Windows](#windows)
- [macOS](#macos)
- [Linux](#linux)

# Windows

## On Command Prompt

### Prerequisites

- [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)
  - C++ Build Tools core features
  - C++ CMake tools for Windows
- [Git for Windows](https://gitforwindows.org)
- [emsdk](https://github.com/emscripten-core/emsdk)
  - [emscripten](https://github.com/emscripten-core/emscripten)

### Instructions

1. Clone OpenSiv3D Repository

```cmd
git clone https://github.com/Siv3D/OpenSiv3D.git
cd OpenSiv3D
```

2. Make a directory to Build. (In this example, make `Web/Build`)

```cmd
mkdir Web/Build
cd Web/Build
```

3. Build OpenSiv3D

```cmd
emcmake cmake -GNinja -DCMAKE_BUILD_TYPE=Release ..
ninja
```

## On Visual Studio 2019

### Prerequisites

- [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)
  - C++ Build Tools core features
  - C++ CMake tools for Windows
- [Visual Studio Project Support for emscripten](https://marketplace.visualstudio.com/items?itemName=KamenokoSoft.emscriptenproj1)
- [Git for Windows](https://gitforwindows.org)
- [emsdk](https://github.com/emscripten-core/emsdk)
  - [emscripten](https://github.com/emscripten-core/emscripten)

### Instructions

(Now Preparing...)

# macOS

## Prerequisites

- [XCode CommandLine Tools](https://apps.apple.com/jp/app/xcode/id497799835)
  - git
  - make
  - python
- [HomeBrew](https://brew.sh/index)
  - CMake
- [emsdk](https://github.com/emscripten-core/emsdk)
  - [emscripten](https://github.com/emscripten-core/emscripten)

## Instructions

1. Clone OpenSiv3D Repository

```cmd
git clone https://github.com/Siv3D/OpenSiv3D.git
cd OpenSiv3D
```

2. Make a directory to Build. (In this example, make `Web/Build`)

```cmd
mkdir Web/Build
cd Web/Build
```

3. Build OpenSiv3D

```cmd
emcmake cmake -DCMAKE_BUILD_TYPE=Release ..
make
```

# Linux

## Prerequisites

- build-essential
  - make
  - CMake
- git-core
- python3
- [emsdk](https://github.com/emscripten-core/emsdk)
  - [emscripten](https://github.com/emscripten-core/emscripten)

## Instructions

1. Clone OpenSiv3D Repository

```cmd
git clone https://github.com/Siv3D/OpenSiv3D.git
cd OpenSiv3D
```

2. Make a directory to Build. (In this example, make `Web/Build`)

```cmd
mkdir Web/Build
cd Web/Build
```

3. Build OpenSiv3D

```cmd
emcmake cmake -DCMAKE_BUILD_TYPE=Release ..
make
```