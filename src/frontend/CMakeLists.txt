add_library(frontend STATIC
    MainWindow.h
    MainWindow.cpp
    MainWindow.ui
)

target_include_directories(frontend PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(frontend PUBLIC Qt6::Widgets backend)  # drop "backend" if frontend doesn't use it