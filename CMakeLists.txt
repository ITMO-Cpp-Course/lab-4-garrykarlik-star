cmake_minimum_required(VERSION 3.20)

project(Lab4 
    VERSION 1.0.0
    DESCRIPTION "Laboratory work #4: RAII and resource management"
    LANGUAGES CXX
)

# C++ standard
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Default build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# Options
option(STRICT_WARNINGS "Enable extra warnings and treat warnings as errors" ON)
option(ENABLE_SANITIZERS "Enable AddressSanitizer" ON)
option(BUILD_TESTS "Build tests" ON)

# Common warnings library
add_library(project_warnings INTERFACE)
if(MSVC)
    target_compile_options(project_warnings INTERFACE
        /W4 /permissive- /Zc:preprocessor /Zc:__cplusplus /utf-8
        $<$<BOOL:${STRICT_WARNINGS}>:/WX>
    )
else()
    target_compile_options(project_warnings INTERFACE
        -Wall -Wextra -Wpedantic
        -Wconversion -Wsign-conversion -Wshadow
        -Wnon-virtual-dtor -Wold-style-cast -Woverloaded-virtual
        -Wnull-dereference -Wdouble-promotion -Wformat=2
        $<$<BOOL:${STRICT_WARNINGS}>:-Werror>
    )
endif()

# Output directories
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# AddressSanitizer (ASan) as an interface target
# Sanitizers are not supported on Windows (neither MSVC nor MinGW)
if(ENABLE_SANITIZERS AND NOT WIN32)
    add_library(project_sanitizers INTERFACE)
    target_compile_options(project_sanitizers INTERFACE 
        $<$<CONFIG:Debug>:-fsanitize=address -fno-omit-frame-pointer>
    )
    target_link_options(project_sanitizers INTERFACE    
        $<$<CONFIG:Debug>:-fsanitize=address>
    )
endif()

# Print configuration summary
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "C++ Standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "Strict warnings: ${STRICT_WARNINGS}")
message(STATUS "Sanitizers: ${ENABLE_SANITIZERS}")
message(STATUS "Build tests: ${BUILD_TESTS}")

# Add subdirectories
add_subdirectory(src/resource_core)

if(BUILD_TESTS)
    include(CTest)
    enable_testing()
    add_subdirectory(tests)
endif()
