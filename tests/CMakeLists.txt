include(FetchContent)

# Fetch Catch2 с конкретным тегом для воспроизводимости
FetchContent_Declare(
    catch2
    GIT_REPOSITORY https://github.com/catchorg/Catch2.git
    GIT_TAG v3.11.0
    GIT_SHALLOW TRUE  # Ускоряет клонирование
)
FetchContent_MakeAvailable(catch2)

# Добавляем тесты
add_executable(resource_tests
    tests.cpp
)

# Линкуем библиотеки
target_link_libraries(resource_tests 
    PRIVATE 
        resource_core 
        project_warnings 
        Catch2::Catch2WithMain
)

if(TARGET project_sanitizers)
    target_link_libraries(resource_tests PRIVATE project_sanitizers)
endif()

# Настройки для MSVC
if(MSVC)
    target_compile_definitions(resource_tests PRIVATE _CRT_SECURE_NO_WARNINGS)
endif()

# Регистрация тестов
include(Catch)
catch_discover_tests(resource_tests)

# Установка выходной директории для исполняемого файла
set_target_properties(resource_tests PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)
