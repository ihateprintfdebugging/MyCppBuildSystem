# ==============================================================================
# GENERAL C++ BUILD SYSTEM TEMPLATE (CMake)
# ==============================================================================
# INSTRUCTIONS FOR USERS / FRIENDS:
# Search for "# [CUSTOMIZE]" in this file to locate all places you need to edit
# when copying this build system template to your own project!
# ==============================================================================

# ------------------------------------------------------------------------------
# STEP 1: Minimum CMake Version & Project Metadata
# ------------------------------------------------------------------------------
cmake_minimum_required(VERSION 3.20)

# [CUSTOMIZE] Change "MyCppProject" to your actual project name and version.
project(MyCppProject VERSION 1.0.0 LANGUAGES CXX)

# Modern CMake policy handling
if(POLICY CMP0167)
    cmake_policy(SET CMP0167 NEW)
endif()

# ------------------------------------------------------------------------------
# STEP 2: Global C++ Standard & Compiler Settings
# ------------------------------------------------------------------------------
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON) # Generates compile_commands.json for IntelliSense / LSP

# Target processor architecture checks (e.g. NVIDIA Jetson ARM64)
if(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64")
    message(STATUS "[BuildSystem] Configuring for Jetson / ARM64 architecture")
    # [CUSTOMIZE] Add ARM64 specific flags here if needed (e.g., -march=armv8-a)
endif()

# Platform-specific compile definitions & system libraries
if(WIN32)
    # Define minimum supported Windows version (Windows 10/11: 0x0A00)
    add_compile_definitions(_WIN32_WINNT=0x0A00)
    # Standard Windows socket and system libraries
    set(PLATFORM_LIBS ws2_32 mswsock)
else()
    # Linux/Unix platforms typically require pthread for multi-threading
    set(PLATFORM_LIBS pthread)
endif()

# Compiler-specific configuration (MSVC)
if(MSVC)
    # /wd4251 and /wd4275 suppress common DLL export warnings for STL/Boost objects
    add_compile_options(/wd4251 /wd4275)
endif()

# ------------------------------------------------------------------------------
# STEP 3: Find Dependencies (via vcpkg or system package manager)
# ------------------------------------------------------------------------------
# [CUSTOMIZE] Browse the vcpkg catalog (e.g. using `vcpkg search <library>`).
# Add package names to your 'vcpkg.json' file, then import them below:
#
# Generic / Symbolic Examples:
# find_package(<PackageName1> CONFIG REQUIRED)
# find_package(<PackageName2> REQUIRED)

# find_package(PackageName CONFIG REQUIRED)

# ------------------------------------------------------------------------------
# STEP 4: Define Core Library / Component Targets
# ------------------------------------------------------------------------------
# [CUSTOMIZE] Add your .cpp source files here.
# Header files (.h / .hpp) can also be listed here for VSCode/IDE project trees.
set(CORE_SOURCES
    # [CUSTOMIZE] Example:
    # src/core.cpp
    # src/utils.cpp
)

# Check if core source files are specified
if(CORE_SOURCES)
    # [CUSTOMIZE] Change target name 'MyCoreLib' to match your project library name
    add_library(MyCoreLib STATIC ${CORE_SOURCES})

    # Set include path so headers in 'src/' can be included as #include "header.hpp"
    target_include_directories(MyCoreLib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)

    # [CUSTOMIZE] Link dependencies required by your core library
    # Replace symbolic placeholders with target names provided by vcpkg packages:
    # e.g., <PackageName>::<TargetName>
    target_link_libraries(MyCoreLib PUBLIC
        ${PLATFORM_LIBS}
        # <PackageName1>::<TargetName1>
        # <PackageName2>::<TargetName2>
    )
endif()

# ------------------------------------------------------------------------------
# STEP 5: Define Main Application Executable Target
# ------------------------------------------------------------------------------
# [CUSTOMIZE] Specify your main entry point file (e.g. src/main.cpp)
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp")
    # [CUSTOMIZE] Change target name 'App' to your desired executable name
    add_executable(App src/main.cpp)

    if(TARGET MyCoreLib)
        target_link_libraries(App PRIVATE MyCoreLib)
    else()
        target_include_directories(App PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
        target_link_libraries(App PRIVATE ${PLATFORM_LIBS})
    endif()
endif()

# ------------------------------------------------------------------------------
# STEP 6: Unit Testing Framework Integration
# ------------------------------------------------------------------------------
# [CUSTOMIZE] Enable CTest and unit testing integration if needed
enable_testing()

# Automatically search for test source files in the 'tests/' directory
file(GLOB TEST_SOURCES "tests/*.cpp")

if(TEST_SOURCES)
    # [CUSTOMIZE] Change test target executable name if desired
    add_executable(unit_tests ${TEST_SOURCES})

    target_link_libraries(unit_tests PRIVATE
        ${PLATFORM_LIBS}
        # <TestFramework>::<TargetName>
    )
    if(TARGET MyCoreLib)
        target_link_libraries(unit_tests PRIVATE MyCoreLib)
    endif()

    # If using GoogleTest or CTest discovery:
    # include(GoogleTest)
    # gtest_discover_tests(unit_tests)
endif()
