cmake_minimum_required(VERSION 3.20)
project(async-executor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Header-only library
add_library(async-executor INTERFACE)
target_include_directories(async-executor INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

# Compiler-specific flags
if(MSVC)
    target_compile_options(async-executor INTERFACE /W4 /permissive-)
else()
    target_compile_options(async-executor INTERFACE -Wall -Wextra -Wpedantic)
endif()

# Tests
option(BUILD_TESTS "Build tests" ON)
if(BUILD_TESTS)
    enable_testing()
    add_executable(test_async tests/test_main.cpp)
    target_link_libraries(test_async PRIVATE async-executor)
    add_test(NAME test_async COMMAND test_async)
endif()

# Examples
option(BUILD_EXAMPLES "Build examples" ON)
if(BUILD_EXAMPLES)
    add_executable(basic_example examples/basic_usage.cpp)
    target_link_libraries(basic_example PRIVATE async-executor)
endif()
