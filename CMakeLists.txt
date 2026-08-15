cmake_minimum_required(VERSION 3.10)

project(lvgl)

set(CMAKE_C_STANDARD 11)#C11
set(CMAKE_CXX_STANDARD 17)#C17
set(CMAKE_C_STANDARD_REQUIRED ON) 
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_BUILD_TYPE Debug)
#set(CMAKE_BUILD_TYPE Release)

cmake_policy(SET CMP0079 NEW)

set(THIRD_PARTY_ROOT "${PROJECT_SOURCE_DIR}/../../ThirdParty")

if(WIN32)
list(APPEND CMAKE_PREFIX_PATH
    "${THIRD_PARTY_ROOT}/install/x86_64-w64-mingw32-release"
)
elseif(UNIX)
list(APPEND CMAKE_PREFIX_PATH
    "${THIRD_PARTY_ROOT}/install/x86_64-linux-gnu-release"
)
endif()

find_package(SDL2 REQUIRED)
include_directories(${SDL2_INCLUDE_DIRS})

find_package(Freetype REQUIRED)
include_directories(${FREETYPE_INCLUDE_DIRS})

find_package(rlottie REQUIRED)

# add_compile_definitions(LV_CONF_INCLUDE_SIMPLE)

add_subdirectory(${THIRD_PARTY_ROOT}/source/ArduinoJson ${CMAKE_BINARY_DIR}/ArduinoJson)

add_subdirectory(${THIRD_PARTY_ROOT}/source/lvgl ${CMAKE_BINARY_DIR}/lvgl)

target_include_directories(lvgl PUBLIC
    ${PROJECT_SOURCE_DIR}/thirdparty_conf/lvgl
)

target_compile_definitions(lvgl PUBLIC
    LV_CONF_INCLUDE_SIMPLE
)
target_link_libraries(lvgl PUBLIC rlottie::rlottie) 

add_subdirectory(${THIRD_PARTY_ROOT}/source/lv_drivers ${CMAKE_BINARY_DIR}/lv_drivers)

target_include_directories(lv_drivers PUBLIC
    ${PROJECT_SOURCE_DIR}/thirdparty_conf/lv_drivers
)

add_subdirectory(${PROJECT_SOURCE_DIR}/mooncake ${CMAKE_BINARY_DIR}/mooncake)

target_link_libraries(mooncake PUBLIC ArduinoJson) 


add_executable(main)

file(GLOB_RECURSE ICONS_SRCS
    ${PROJECT_SOURCE_DIR}/asset/icons/*.c
    ${PROJECT_SOURCE_DIR}/asset/icons/*.cpp
)

set(MAIN_SOURCES
    ${ICONS_SRCS}
    ${PROJECT_SOURCE_DIR}/main.cpp
    ${PROJECT_SOURCE_DIR}/mouse_cursor_icon.c
)

target_sources(main PRIVATE
    ${MAIN_SOURCES}
)

target_include_directories(main PRIVATE
    ${PROJECT_SOURCE_DIR}
)

target_compile_definitions(main PRIVATE
    LV_CONF_INCLUDE_SIMPLE
)

target_compile_options(main PRIVATE -O2)

target_link_libraries(main PRIVATE  
    lvgl::drivers 
    lvgl::lvgl 
    lvgl_examples 
    lvgl::demos 
    Freetype::Freetype
    rlottie::rlottie
    SDL2::SDL2
    mooncake
    ArduinoJson
)

set_target_properties(main PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/output
) 






