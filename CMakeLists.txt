
cmake_minimum_required(VERSION 3.24)

project(3dShooter
    VERSION 1.0
    LANGUAGES C CXX
)

# C++ configuration
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
# Dependency management
include(FetchContent)



FetchContent_Declare(
    SDL3
    GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
    GIT_TAG release-3.4.22
    GIT_SHALLOW TRUE
)

FetchContent_MakeAvailable(SDL3)



FetchContent_Declare(
    glad
    GIT_REPOSITORY https://github.com/Dav1dde/glad.git
    GIT_TAG v2.0.8
    GIT_SHALLOW TRUE
    SOURCE_SUBDIR cmake
)

FetchContent_MakeAvailable(glad)


glad_add_library(
    glad_gl_core
    STATIC
    REPRODUCIBLE
    API gl:core=4.5
)

add_executable(main
    main.cpp
)

# Include project headers
target_include_directories(main
    PRIVATE
        ${PROJECT_SOURCE_DIR}/include
)


target_link_libraries(main
    PRIVATE
        SDL3::SDL3
        glad_gl_core
)

target_compile_options(main
    PRIVATE
        -Wall
        -Wextra
        -Wpedantic
)


