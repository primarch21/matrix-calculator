# Включение Google Test через FetchContent
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG release-1.12.1
)

# Для C++17 может потребоваться более новая версия - используйте последний стабильный тег
# GIT_TAG v1.14.0  # раскомментируйте если будут проблемы с совместимостью

FetchContent_MakeAvailable(googletest)

# Создание исполняемого файла тестов
add_executable(matrix_tests test_matrix.cpp)

# Настройка зависимостей и включений
target_link_libraries(matrix_tests PRIVATE
    gtest_main
    matrix_lib  # ← ДОБАВЬТЕ эту строку для линковки с вашей библиотекой
)

target_include_directories(matrix_tests PRIVATE
    ${CMAKE_SOURCE_DIR}/include
)

# Добавление теста в CTest
add_test(NAME MatrixTests COMMAND matrix_tests)
