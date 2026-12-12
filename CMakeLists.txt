cmake_minimum_required(VERSION 3.18)
project(petit_planet_fps_unlocker LANGUAGES CXX)

if(NOT ANDROID_ABI STREQUAL "arm64-v8a")
    message(FATAL_ERROR "Unsupported ABI: ${ANDROID_ABI} (only arm64-v8a is supported)")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(ENABLE_LOG "Enable Android logcat output" OFF)

add_library(petit_planet_fps SHARED src/main.cpp)
target_include_directories(petit_planet_fps PRIVATE include)

target_compile_options(petit_planet_fps PRIVATE
    -Wall -Wextra -Wpedantic
    -O3 -ffunction-sections -fdata-sections
)

target_link_options(petit_planet_fps PRIVATE
    -Wl,--gc-sections
    -Wl,--strip-all
    -Wl,-z,max-page-size=16384
)

set_target_properties(petit_planet_fps PROPERTIES
    PREFIX ""
    OUTPUT_NAME "arm64-v8a"
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

if(ENABLE_LOG)
    target_compile_definitions(petit_planet_fps PRIVATE ENABLE_LOG)
    target_link_libraries(petit_planet_fps PRIVATE log)
endif()
