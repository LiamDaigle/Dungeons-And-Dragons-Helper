cmake_minimum_required(VERSION 3.16)
project(DungeonsAndDragonsHelper LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 REQUIRED COMPONENTS Core Widgets)  # adjust: Quick, Gui, etc.

add_subdirectory(backend)
add_subdirectory(frontend)
add_subdirectory(app)