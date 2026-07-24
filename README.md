# General C++ Build System Template & Tutorial

Welcome! This repository serves as a **universal C++ build system template** designed for modern cross-platform development using **CMake**, **vcpkg** (in Manifest Mode), and **VSCode**. 

Whether you are developing on **Windows (MSVC or MSYS2 MinGW)**, **Linux (GCC/Clang)**, or targeting embedded devices like **NVIDIA Jetson**, this template provides a standardized structure to easily build code and manage dependencies.

---

## Table of Contents

1. [Project Overview & File Layout](#project-overview--file-layout)
2. [File Modification Guide (What to Edit Where)](#file-modification-guide-what-to-edit-where)
   - [`CMakeLists.txt`](#1-cmakelists-txt)
   - [`vcpkg.json`](#2-vcpkg-json)
   - [`CMakePresets.json`](#3-cmakepresets-json)
   - [`launch.json`](#4-launch-json)
3. [Prerequisites & Toolchain Setup](#prerequisites--toolchain-setup)
   - [Windows Setup (MSVC & MSYS2 MinGW)](#windows-setup)
   - [Linux Setup (Ubuntu / Debian / Arch / Fedora)](#linux-setup)
   - [vcpkg Package Manager Setup](#vcpkg-package-manager-setup)
4. [Building and Debugging in VSCode](#building-and-debugging-in-vscode)
5. [Command Line (CLI) Build Commands](#command-line-cli-build-commands)
6. [How to Use This Template in Your Own Project](#how-to-use-this-template-in-your-own-project)

---

## Project Overview & File Layout

When copying this template into your project, your directory structure will look like this:

```text
MyProject/
├── .vscode/
│   └── launch.json        <-- VSCode debug launch configurations (moved from root)
├── src/
│   ├── main.cpp           <-- Application entry point
│   └── core.cpp           <-- Your source files
├── tests/
│   └── main.cpp           <-- GoogleTest unit test files
├── CMakeLists.txt         <-- Main CMake configuration script
├── CMakePresets.json      <-- Pre-configured build & configure presets
├── vcpkg.json             <-- Dependency manifest file
├── launch.json            <-- Template debug configuration file
└── README.md              <-- This guide
```

---

## File Modification Guide (What to Edit Where)

### 1. `CMakeLists.txt`
This file controls how CMake compiles your C++ code, links libraries, and builds test executables. Open `CMakeLists.txt` and search for `# [CUSTOMIZE]` tags to locate every configurable section:

- **Project Metadata (Step 1)**:
  ```cmake
  # [CUSTOMIZE] Change project name and version
  project(MyProject VERSION 1.0.0 LANGUAGES CXX)
  ```
- **Dependencies (Step 3)**:
  Browse packages on vcpkg (using `vcpkg search <library>`), add them to `vcpkg.json`, and import them into `CMakeLists.txt` using symbolic names:
  ```cmake
  # Generic Symbolic Package Imports
  find_package(<PackageName1> CONFIG REQUIRED)
  find_package(<PackageName2> REQUIRED)
  ```
- **Core Library Target (Step 4)**:
  Add your `.cpp` source files to `CORE_SOURCES` and link discovered library targets:
  ```cmake
  set(CORE_SOURCES src/core.cpp src/utils.cpp)
  add_library(MyCoreLib STATIC ${CORE_SOURCES})
  target_link_libraries(MyCoreLib PUBLIC
      ${PLATFORM_LIBS}
      <PackageName1>::<TargetName1>
  )
  ```
- **Executable Target (Step 5)**:
  Set the entry point source (e.g. `src/main.cpp`) and application name:
  ```cmake
  add_executable(App src/main.cpp)
  target_link_libraries(App PRIVATE MyCoreLib)
  ```
- **Unit Testing Target (Step 6)**:
  `CMakeLists.txt` automatically discovers test files matching `tests/*.cpp` and allows linking your testing framework target.

---

### 2. `vcpkg.json`
This file uses **vcpkg Manifest Mode**. Rather than pre-loading specific libraries, this template uses symbolic package placeholders so users can browse and add whichever libraries their project requires.

Here is the template `vcpkg.json` configuration:

```json
{
  "name": "my-cpp-project",
  "version": "1.0.0",
  "description": "General C++ build system template (vcpkg manifest mode)",
  "dependencies": [
    "package-name-1",
    "package-name-2"
  ]
}
```

#### How to Browse & Add Packages from vcpkg:
1. **Browse Packages**:
   - Web Search: Search online for the open-source C++ vcpkg package catalog.
   - Command Line: Run `vcpkg search <library-name>` in your terminal.
2. **Add to `vcpkg.json`**:
   - Replace `"package-name-1"` with the exact package name found in vcpkg (e.g. `"fmt"`, `"nlohmann-json"`, `"boost-asio"`, `"sfml"`).
   - If a package supports features, add it as an object:
     ```json
     {
       "name": "drogon",
       "features": ["sqlite3", "orm"]
     }
     ```
3. **Import in `CMakeLists.txt`**:
   - Check the CMake installation usage instructions provided by vcpkg after installing a package.
   - Add `find_package(<PackageName> CONFIG REQUIRED)` and `target_link_libraries(MyCoreLib PUBLIC <PackageName>::<TargetName>)` in `CMakeLists.txt`.

---

### 3. `CMakePresets.json`

`CMakePresets.json` defines uniform build configurations across operating systems:
- **`ninja-windows-debug`**: Windows debug build using Ninja generator and MSVC (`cl.exe`).
- **`ninja-linux-debug`**: Linux debug build using Ninja and GCC/Clang.
- **`default-windows`**: Windows build using Visual Studio solution files.
- **`jetson-nano`**: Cross-platform / native release build for ARM64 Linux (NVIDIA Jetson).

#### Important Configurations to Update in `CMakePresets.json`:

1. **Where to Write the `vcpkg` Toolchain Path (`CMAKE_TOOLCHAIN_FILE`)**:
   - In `CMakePresets.json`, locate `<PathToVCPKG>` under `"cacheVariables"`.
   - Replace `<PathToVCPKG>` with the absolute path to your local `vcpkg` installation:
     ```json
     "cacheVariables": {
       "CMAKE_TOOLCHAIN_FILE": "C:/vcpkg/scripts/buildsystems/vcpkg.cmake"
     }
     ```
   - Alternatively, if you set the `VCPKG_ROOT` environment variable on your system, you can use:
     ```json
     "cacheVariables": {
       "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
     }
     ```

2. **The `vcpkg_installed/` Folder Path**:
   - In Manifest Mode, `vcpkg` builds and installs all project dependencies into a local `vcpkg_installed/` directory inside your project folder.
   - This path is configured in `CMakePresets.json` under `"environment"`:
     ```json
     "environment": {
       "VCPKG_DEFAULT_BINARY_CACHE": "${sourceDir}/vcpkg_installed/"
     }
     ```
   - Make sure your project folder contains (or allows creating) the `vcpkg_installed/` folder so vcpkg can store locally installed libraries.
   - > **Tip**: Add `vcpkg_installed/` and `build/` to your project's `.gitignore` file to avoid tracking compiled binary artifacts in Git!

---

### 4. `launch.json`
The root `launch.json` provides standard launch configurations for VSCode debugging:
- **Windows MSVC Debugger** (`cppvsdbg`): Debugs `.exe` files built with Visual Studio compiler.
- **MinGW / Linux GDB** (`cppdbg`): Debugs executables built with GCC or Clang using GDB.

> **IMPORTANT VSCODE STEP**: To allow VSCode to automatically detect your debug settings:
> 1. Create a folder named `.vscode` in your project root.
> 2. Move `launch.json` into `.vscode/launch.json`.

---

## Prerequisites & Toolchain Setup

### Windows Setup

#### Option A: Visual Studio (MSVC) — Recommended for Windows
1. Download Visual Studio Community Installer from the official Visual Studio site.
2. Run the installer and select the workload: **Desktop development with C++**.
3. Under the installation details panel, ensure the following items are selected:
   - MSVC v143 - VS 2022 C++ x64/x86 build tools
   - C++ CMake tools for Windows
   - Ninja build tool
4. Complete installation.

#### Option B: MSYS2 MinGW-w64 — Recommended for GCC/Clang on Windows
1. Download and run the installer from the official MSYS2 site.
2. Open the **MSYS2 MinGW 64-bit** terminal (or MSYS2 UCRT64 terminal) from the Start Menu.
3. Update package database and core packages:
   ```bash
   pacman -Syu
   ```
4. Install the MinGW-w64 toolchain, CMake, Ninja, and Git:
   ```bash
   pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-cmake mingw-w64-x86_64-ninja mingw-w64-x86_64-git
   ```
5. Add MinGW binaries to your System Environment Variables (`PATH`):
   - Open Windows Search -> search for **Edit the system environment variables**.
   - Click **Environment Variables...**.
   - Under **System variables**, select `Path` and click **Edit...**.
   - Click **New** and add: `C:\msys64\mingw64\bin` (or `C:\msys64\ucrt64\bin`).
   - Click **OK** to save.

---

### Linux Setup

Install essential development packages, GCC/Clang compiler toolchain, CMake, Ninja, and dependency utilities using your distro's package manager:

#### Ubuntu / Debian / WSL
```bash
sudo apt update
sudo apt install -y build-essential g++ clang cmake ninja-build git tar curl zip unzip pkg-config
```

#### Arch Linux / Manjaro
```bash
sudo pacman -S --needed base-devel gcc clang cmake ninja git tar curl zip unzip pkgconf
```

#### Fedora / RHEL
```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install gcc-c++ clang cmake ninja-build git tar curl zip unzip pkgconf-pkg-config
```

---

### vcpkg Package Manager Setup

`vcpkg` is Microsoft's open-source C/C++ package manager used by this build system to automatically resolve dependencies.

#### Installing vcpkg on Windows
1. Open PowerShell or Command Prompt and clone vcpkg from its repository:
   ```cmd
   git clone <vcpkg-repository-url> C:\vcpkg
   ```
2. Bootstrap vcpkg:
   ```cmd
   cd C:\vcpkg
   .\bootstrap-vcpkg.bat
   ```
3. Set the `VCPKG_ROOT` environment variable:
   - Add a System Variable named `VCPKG_ROOT` with value `C:\vcpkg`.
   - Add `C:\vcpkg` to your System `PATH`.

#### Installing vcpkg on Linux
1. Open terminal and clone vcpkg from its repository:
   ```bash
   git clone <vcpkg-repository-url> ~/vcpkg
   ```
2. Bootstrap vcpkg:
   ```bash
   cd ~/vcpkg
   ./bootstrap-vcpkg.sh
   ```
3. Set the environment variable in your `~/.bashrc` or `~/.zshrc`:
   ```bash
   echo 'export VCPKG_ROOT=$HOME/vcpkg' >> ~/.bashrc
   echo 'export PATH=$VCPKG_ROOT:$PATH' >> ~/.bashrc
   source ~/.bashrc
   ```

---

## Building and Debugging in VSCode

### Step 1: Install Required VSCode Extensions
Open VSCode (`Ctrl+P`) and install the following extensions:
- **C/C++** (`ms-vscode.cpptools`)
- **CMake Tools** (`ms-vscode.cmake-tools`)

### Step 2: Open Project in VSCode
Open the project directory in VSCode (`File > Open Folder...`).

### Step 3: Select CMake Preset
- Click on the **CMake** status bar icon at the bottom of VSCode (or open Command Palette `Ctrl+Shift+P` -> `CMake: Select Configure Preset`).
- Select the preset matching your OS:
  - Windows (MSVC): `ninja-windows-debug` or `default-windows`
  - Linux: `ninja-linux-debug`
  - Jetson / ARM64: `jetson-nano`

### Step 4: Configure & Build
- CMake Tools will automatically run CMake configuration and vcpkg package installation.
- Press **`F7`** or click **Build** on the bottom status bar to compile the project.

### Step 5: Debugging & Running
- Move `launch.json` into a `.vscode/` folder in your project root.
- Press **`F5`** or go to the **Run & Debug** panel (`Ctrl+Shift+D`) to start debugging.

### Step 6: Running Tests
- Open the **Testing** tab in VSCode activity bar (`Ctrl+Shift+T`).
- Click **Run All Tests** to execute unit tests discovered by GoogleTest.

---

## Command Line (CLI) Build Commands

You can also build the project directly from the terminal without VSCode:

```bash
# 1. Configure the build using a preset (e.g., ninja-windows-debug or ninja-linux-debug)
cmake --preset ninja-windows-debug

# 2. Compile the project
cmake --build build

# 3. Run unit tests
ctest --test-dir build --output-on-failure

# 4. Run the compiled application
./build/App.exe   # (or ./build/App on Linux)
```

---

## How to Use This Template in Your Own Project

To use this build system in your own C++ project:

1. **Copy Files**: Copy `CMakeLists.txt`, `vcpkg.json`, `CMakePresets.json`, and `launch.json` into your project directory.
2. **Setup VSCode Folder**: Create a `.vscode` directory and move `launch.json` inside (`.vscode/launch.json`).
3. **Declare Dependencies**: Open `vcpkg.json` and add any C++ libraries your project needs.
4. **Customize CMake**: Open `CMakeLists.txt`, search for `# [CUSTOMIZE]`, and update your project name, source files (`.cpp`), and link libraries.
5. **Build & Run**: Open the directory in VSCode or run `cmake --preset ninja-windows-debug` from the terminal!
