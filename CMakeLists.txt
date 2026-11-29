cmake_minimum_required(VERSION 3.16)
project(CrafClone LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

add_executable(CrafClone src/main.cpp)

# Vendored raylib is used when it exists for this platform (Windows ships prebuilt binaries
# in libs/raylib). Everywhere else, use the system raylib:
#   Arch    : sudo pacman -S raylib
#   Debian  : sudo apt install libraylib-dev
#   macOS   : brew install raylib
if(WIN32 AND EXISTS ${CMAKE_SOURCE_DIR}/libs/raylib/lib/libraylib.a)
    target_include_directories(CrafClone PRIVATE libs/raylib/include)
    target_link_libraries(CrafClone PRIVATE
        ${CMAKE_SOURCE_DIR}/libs/raylib/lib/libraylib.a
        winmm gdi32 opengl32
    )
else()
    find_package(raylib 4.0 REQUIRED)
    target_link_libraries(CrafClone PRIVATE raylib)
    if(APPLE)
        target_link_libraries(CrafClone PRIVATE "-framework IOKit" "-framework Cocoa"
            "-framework OpenGL" "-framework CoreVideo")
    endif()
endif()
