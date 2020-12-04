# Windows

## On Command Prompt

### Prerequisites

- CMake
- ninja
- Git for Windows
- emscripten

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

(Now Preparing...)

# macOS

## Prerequisites

- Xcode CommandLine Tools
  - git
  - make
  - CMake
- emscripten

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
- emscripten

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