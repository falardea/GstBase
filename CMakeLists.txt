cmake_minimum_required(VERSION 3.16)

project(GstBase VERSION 0.0.1  LANGUAGES C)

set(CMAKE_C_STANDARD 11)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GST REQUIRED gstreamer-1.0>=1.4 gstreamer-app-1.0>=1.4)
include_directories(${GST_INCLUDE_DIRS})
link_directories(${GST_LIBRARY_DIRS})
add_definitions(${GST_CFLAGS_OTHER})

set(PROJECT_SOURCE_DIR      ./src)
set(PROJECT_BINARY_DIR      ./target)

# Customize as necessary
set(PROJECT_TARGET      gst_base)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR})

add_compile_options(${CMAKE_C_FLAGS} -Wall -Wextra -rdynamic)
add_link_options(-rdynamic)

set(MY_SOURCES
    src/main.c
)

include_directories(${PROJECT_SOURCE_DIR})
add_executable(${PROJECT_TARGET} ${MY_SOURCES})

target_include_directories(${PROJECT_TARGET} PRIVATE ${GST_INCLUDE_DIRS})
target_link_libraries(${PROJECT_TARGET} PRIVATE ${GST_LIBRARIES})
target_include_directories(${PROJECT_TARGET} PUBLIC "${PROJECT_BINARY_DIR}")