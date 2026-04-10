add_library(resource_core STATIC)

target_sources(resource_core PRIVATE
    src/ResourceError.cpp
    src/FileHandle.cpp
    src/ResourceManager.cpp
)

target_link_libraries(resource_core 
    PUBLIC 
        project_warnings
)

if(TARGET project_sanitizers)
    target_link_libraries(resource_core PRIVATE project_sanitizers)
endif()

target_include_directories(resource_core
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

# Установка выходного имени библиотеки
set_target_properties(resource_core PROPERTIES
    OUTPUT_NAME "resource_core"
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib"
)

# MSVC-specific settings
if(MSVC)
    target_compile_definitions(resource_core PRIVATE _CRT_SECURE_NO_WARNINGS)
endif()
