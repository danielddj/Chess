cmake_minimum_required(VERSION 3.28.3)

project(ChessGame VERSION 1.0 LANGUAGES CXX)

option(BUILD_TESTS "Enable building of the project's tests." OFF)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(BUILD_TESTS)
    add_subdirectory(tests)
endif()

add_subdirectory(src)
