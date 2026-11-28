add_library(backend STATIC
    Backend.cpp
    Backend.h
)

target_include_directories(backend PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(backend PUBLIC Qt6::Core)