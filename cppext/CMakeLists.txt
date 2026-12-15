cmake_minimum_required(VERSION 3.21)
project(game-ext VERSION 1.0.0)
include(cmake/CompilerOptions.cmake)
configure_file(
    ${PROJECT_SOURCE_DIR}/version.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/version.h
    @ONLY
)

set(CMAKE_CXX_STANDARD 17)

if(MSVC)
    # active multi-thread compliation flag on msvc
    # cmake_host_system_information(RESULT CPU_NUMBER_OF_LOGICAL_CORES QUERY NUMBER_OF_LOGICAL_CORES)
    # set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /MP${CPU_NUMBER_OF_LOGICAL_CORES}")    
    # Replace /MD with /MT for static runtime library
    foreach(config "" "_DEBUG" "_RELEASE" "_MINSIZEREL" "_RELWITHDEBINFO")
        string(REGEX REPLACE "/MD" "/MT" CMAKE_CXX_FLAGS${config} "${CMAKE_CXX_FLAGS${config}}")
        string(REGEX REPLACE "/MD" "/MT" CMAKE_C_FLAGS${config} "${CMAKE_C_FLAGS${config}}")
    endforeach()
endif()

add_subdirectory(vendor)

file(GLOB_RECURSE SRC
    "${PROJECT_SOURCE_DIR}/src/*.h" 
    "${PROJECT_SOURCE_DIR}/src/*.hpp"
    "${PROJECT_SOURCE_DIR}/src/*.c" 
    "${PROJECT_SOURCE_DIR}/src/*.cpp"
)

add_library(${PROJECT_NAME} SHARED ${SRC} )
godotcpp_target_options(${PROJECT_NAME})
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
