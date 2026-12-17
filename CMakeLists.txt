cmake_minimum_required(VERSION 3.21)
project(Aether VERSION 1.0.0)

add_subdirectory(${GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

file(GLOB_RECURSE AETHER_SOURCES CONFIGURE_DEPENDS
    src/*.cpp
)

add_library(${PROJECT_NAME} SHARED ${AETHER_SOURCES})
setup_geode_mod(${PROJECT_NAME})
