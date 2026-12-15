cmake_minimum_required(VERSION 3.21)
project(game-ext VERSION 1.0.0)
configure_file(
    ${PROJECT_SOURCE_DIR}/version.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/version.h
    @ONLY
)

set(CMAKE_CXX_STANDARD 17)

add_subdirectory(vendor)

file(GLOB_RECURSE SRC
    "${PROJECT_SOURCE_DIR}/src/*.h" 
    "${PROJECT_SOURCE_DIR}/src/*.hpp"
    "${PROJECT_SOURCE_DIR}/src/*.c" 
    "${PROJECT_SOURCE_DIR}/src/*.cpp"
)

add_library(${PROJECT_NAME} SHARED ${SRC} )

include(cmake/CompilerOptions.cmake)
AddBuildOptions(${PROJECT_NAME})

target_link_libraries(${PROJECT_NAME} 
	PRIVATE 
	godot::cpp
	spdlog::spdlog
    breakpad_client
)

target_include_directories(${PROJECT_NAME}
    PUBLIC
    ${PROJECT_SOURCE_DIR}/src
    ${CMAKE_CURRENT_BINARY_DIR}
)

include(cmake/SymbolUtilities.cmake)
# string(TOLOWER "${CMAKE_SYSTEM_NAME}" SYSTEM_NAME)
# string(TOLOWER "${CMAKE_BUILD_TYPE}" BUILD_TYPE)
# set(OUTPUT_NAME "${PROJECT_NAME}.${SYSTEM_NAME}.${BUILD_TYPE}.${ARCH}")
# set_target_properties(${PROJECT_NAME} 
#     PROPERTIES
#         CXX_EXTENSIONS OFF
#         OUTPUT_NAME    ${OUTPUT_NAME}
# )
AddSymbolUtilities(${PROJECT_NAME})
