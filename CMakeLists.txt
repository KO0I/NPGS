cmake_minimum_required(VERSION 3.28)

set(VCPKG_MANIFEST_DIR "${CMAKE_CURRENT_SOURCE_DIR}/NPGS" CACHE PATH "vcpkg manifest directory")

project(NPGS LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)
set(CMAKE_CXX_SCAN_FOR_MODULES OFF)

file(GLOB_RECURSE NPGS_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/NPGS/Sources/*.cpp"
)

list(FILTER NPGS_SOURCES EXCLUDE REGEX "\\.bak$")

add_executable(NPGS ${NPGS_SOURCES})

if(UNIX AND NOT APPLE)
    set_target_properties(NPGS PROPERTIES
        SKIP_BUILD_RPATH TRUE
        RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/NPGS"
    )
endif()

target_include_directories(NPGS PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/NPGS/Sources"
)

target_precompile_headers(NPGS PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/NPGS/Sources/stdafx.h"
)

target_compile_definitions(NPGS PRIVATE
    _CRT_SECURE_NO_WARNINGS
    $<$<CONFIG:Debug>:_DEBUG>
    $<$<CONFIG:Release>:_RELEASE>
    $<$<PLATFORM_ID:Windows>:NOMINMAX>
)

if(MSVC)
    target_compile_options(NPGS PRIVATE /utf-8)
else()
    target_compile_options(NPGS PRIVATE -pthread -Wno-cpp)
    target_link_options(NPGS PRIVATE -pthread)
endif()

find_package(Vulkan REQUIRED)
find_package(assimp CONFIG REQUIRED)
find_package(Freetype REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(gli CONFIG REQUIRED)
find_package(imgui CONFIG REQUIRED)
find_package(magic_enum CONFIG REQUIRED)
find_package(nlohmann_json CONFIG REQUIRED)
find_package(spdlog CONFIG REQUIRED)
find_package(spirv_cross_core CONFIG REQUIRED)
find_package(spirv_cross_glsl CONFIG REQUIRED)
find_package(spirv_cross_cpp CONFIG REQUIRED)
find_package(spirv_cross_reflect CONFIG REQUIRED)
find_package(Python3 COMPONENTS Interpreter REQUIRED)
find_program(GLSLC_EXECUTABLE glslc REQUIRED)

find_path(FAST_CPP_CSV_PARSER_INCLUDE_DIR fast-cpp-csv-parser/csv.h REQUIRED)
find_path(STB_INCLUDE_DIR stb_image.h REQUIRED)
find_path(VMA_INCLUDE_DIR vk_mem_alloc.h REQUIRED)

if(UNIX AND NOT APPLE)
    find_library(NPGS_VULKAN_LOADER_LIBRARY
        NAMES vulkan
        PATHS /usr/lib /usr/lib64 /lib /lib64
        NO_DEFAULT_PATH
        REQUIRED
    )
else()
    set(NPGS_VULKAN_LOADER_LIBRARY Vulkan::Vulkan)
endif()

target_include_directories(NPGS PRIVATE
    ${Vulkan_INCLUDE_DIRS}
    "${FAST_CPP_CSV_PARSER_INCLUDE_DIR}"
    "${STB_INCLUDE_DIR}"
    "${VMA_INCLUDE_DIR}"
)

target_link_libraries(NPGS PRIVATE
    ${NPGS_VULKAN_LOADER_LIBRARY}
    assimp::assimp
    Freetype::Freetype
    glfw
    glm::glm
    gli
    imgui::imgui
    magic_enum::magic_enum
    nlohmann_json::nlohmann_json
    spdlog::spdlog
    spirv-cross-core
    spirv-cross-cpp
    spirv-cross-glsl
    spirv-cross-reflect
)

add_custom_target(NPGS_shaders
    COMMAND "${CMAKE_COMMAND}" -E env "GLSLC=${GLSLC_EXECUTABLE}"
            "${Python3_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/NPGS/Tools/ShaderCompiler/CompileShaders.py"
    WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
    COMMENT "Compiling NPGS shaders"
    VERBATIM
)

add_dependencies(NPGS NPGS_shaders)
