cmake_minimum_required(VERSION 3.12)
project(godot-cppext)
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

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
add_subdirectory(cppext)

if (EXISTS "${CMAKE_BINARY_DIR}/compile_commands.json")
    file(COPY "${CMAKE_BINARY_DIR}/compile_commands.json" DESTINATION "${CMAKE_SOURCE_DIR}")
endif()
