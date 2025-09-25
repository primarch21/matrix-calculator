cmake_minimum_required(VERSION 3.20)
project(Matrix_Calculator VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(CTest)

# Основная библиотека
add_library(matrix_lib src/matrix.cpp)
target_include_directories(matrix_lib PUBLIC include)

# Основное приложение
add_executable(matrix_calculator src/main.cpp)
target_link_libraries(matrix_calculator PRIVATE matrix_lib)

enable_testing()

# ПРАВИЛЬНОЕ подключение tests поддиректории
if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/tests/CMakeLists.txt)
    add_subdirectory(tests)  # ← ИСПРАВЛЕНО: было add_subdirectory(matrix_tests)
else()
    message(WARNING "Tests directory or CMakeLists.txt in tests not found - skipping tests")
endif()
