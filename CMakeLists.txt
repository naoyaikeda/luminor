cmake_minimum_required(VERSION 3.10)
project(luminor CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(LUMINOR_BUILD_RGBA "Build RGBA version of luminor" OFF)

# Find Halide package
find_package(Halide REQUIRED)

# Helper to find Halide tools directory (for GenGen.cpp, halide_image_io.h, etc.)
# It might be in share/Halide/tools, tools/, or similar locations relative to install dir
find_path(HALIDE_TOOLS_DIR NAMES GenGen.cpp halide_image_io.h
    HINTS
    ${Halide_DIR}/share/Halide/tools
    ${Halide_DIR}/tools
    ${Halide_INCLUDE_DIRS}/../share/Halide/tools
    ${Halide_INCLUDE_DIRS}/../tools
    DOC "Path to Halide tools directory"
)

if (NOT HALIDE_TOOLS_DIR)
    message(WARNING "Halide tools directory not found. You might need to specify it manually via -DHALIDE_TOOLS_DIR=...")
endif()

# Generator Source
set(GENERATOR_SRC luminor_gen.cpp)
if (EXISTS "${HALIDE_TOOLS_DIR}/GenGen.cpp")
    list(APPEND GENERATOR_SRC "${HALIDE_TOOLS_DIR}/GenGen.cpp")
else()
    message(WARNING "GenGen.cpp not found at ${HALIDE_TOOLS_DIR}. Generator build might fail if main() is missing.")
endif()

# Build the Generator Executable
add_executable(luminor_gen ${GENERATOR_SRC})
target_link_libraries(luminor_gen PRIVATE Halide::Halide)
target_include_directories(luminor_gen PRIVATE ${HALIDE_TOOLS_DIR})

# Determine function name based on option
if (LUMINOR_BUILD_RGBA)
    target_compile_definitions(luminor_gen PRIVATE BUILD_RGBA)
    set(FUNCTION_NAME "luminor_rgba")
else()
    set(FUNCTION_NAME "luminor")
endif()

# Directory for generated files
set(GEN_DIR "${CMAKE_CURRENT_BINARY_DIR}/generated")
file(MAKE_DIRECTORY ${GEN_DIR})

# Halide Target
# "host" is usually sufficient to target the machine we are running on.
# For cross-compiling, this would need to be adjustable.
set(HL_TARGET "host")

# Output extension for object files
# Halide generators on Windows (including MinGW) typically produce .obj files by default
if(WIN32 OR MINGW)
    set(OBJ_EXT ".obj")
else()
    set(OBJ_EXT ".o")
endif()

# 1. Generate the pipeline object and header
add_custom_command(
    OUTPUT ${GEN_DIR}/${FUNCTION_NAME}${OBJ_EXT} ${GEN_DIR}/${FUNCTION_NAME}.h
    COMMAND luminor_gen -g ${FUNCTION_NAME} -o ${GEN_DIR} -e h,o target=${HL_TARGET}-no_runtime
    DEPENDS luminor_gen
)

# 2. Generate the runtime object
# We generate it as an object file so we can merge it into the static library easily
add_custom_command(
    OUTPUT ${GEN_DIR}/halide_runtime${OBJ_EXT}
    COMMAND luminor_gen -r halide_runtime -o ${GEN_DIR} -e o target=${HL_TARGET}
    DEPENDS luminor_gen
)

# 3. Create the Static Library
# This library contains both the pipeline code and the Halide runtime.
add_library(luminor STATIC ${GEN_DIR}/${FUNCTION_NAME}${OBJ_EXT} ${GEN_DIR}/halide_runtime${OBJ_EXT})
set_target_properties(luminor PROPERTIES LINKER_LANGUAGE CXX)

# Expose the generated header directory to consumers of this library
target_include_directories(luminor PUBLIC ${GEN_DIR})

# Sample Application (samplemain)
# Requires PNG and JPEG for image I/O
find_package(PNG)
find_package(JPEG)

if (PNG_FOUND AND JPEG_FOUND)
    add_executable(samplemain samplemain.cpp)
    target_link_libraries(samplemain PRIVATE luminor PNG::PNG JPEG::JPEG)

    # Include directories for local headers (HalideBuffer.h) and Halide tools (halide_image_io.h)
    target_include_directories(samplemain PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
    target_include_directories(samplemain PRIVATE ${HALIDE_TOOLS_DIR})

    if (LUMINOR_BUILD_RGBA)
        target_compile_definitions(samplemain PRIVATE RUN_RGBA)
    endif()

    # If on Windows/MinGW, might need some extra system libs if not handled by CMake/Halide automatically
    if(MINGW)
        # Halide runtime might depend on these (though ideally handled by Halide package or generator)
        # target_link_libraries(samplemain PRIVATE dl pthread) # Not for MinGW usually
    endif()
else()
    message(STATUS "PNG or JPEG not found. Skipping samplemain build.")
endif()
