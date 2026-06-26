cmake_minimum_required(VERSION 3.16)

project(benwareide LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets)

add_executable(benwareide
    src/main.cpp
)

target_include_directories(benwareide
    PUBLIC
        ${CMAKE_SOURCE_DIR}/include
)

target_link_libraries(benwareide
    PRIVATE
        Qt6::Core
        Qt6::Gui
        Qt6::Widgets
)

target_compile_options(benwareide
    PRIVATE
        -Wall
        -Wextra
        -Wpedantic
)
