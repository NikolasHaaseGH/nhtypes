cmake_minimum_required(VERSION 4.0.1)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Enable standard library modules (import std;)
if(CMAKE_VERSION VERSION_GREATER_EQUAL "4.5.0")
    # No experimental flag required anymore.

elseif(CMAKE_VERSION VERSION_GREATER_EQUAL "4.4.0")
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD
        "f35a9ac6-8463-4d38-8eec-5d6008153e7d")

elseif(CMAKE_VERSION VERSION_GREATER_EQUAL "4.3.0")
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD
        "451f2fe2-a8a2-47c3-bc32-94786d8fc91b")

elseif(CMAKE_VERSION VERSION_GREATER_EQUAL "4.0.3")
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD
        "d0edc3af-4c50-42ea-a356-e2862fe7a444")

elseif(CMAKE_VERSION VERSION_GREATER_EQUAL "4.0.0")
    set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD
        "a9e1cf81-9932-4810-974b-6eccaf14e457")

else()
    message(FATAL_ERROR "CMake 3.30 or newer is required for import std.")
endif()

set(CMAKE_CXX_SCAN_FOR_MODULES ON)

if(CMAKE_VERSION VERSION_LESS "4.5.0")
    set(CMAKE_CXX_MODULE_STD ON)
endif()

project(
  nhtypes
  VERSION 1.0
  DESCRIPTION "Introduces Integers/Decimals and Booleans with runtime error checking"
  LANGUAGES CXX)

set(MODULES 
    "src/types.cppm"
    "src/common.cppm"
    "src/boolean.cppm"
    "src/decimals.cppm"
    "src/integers.cppm"
     "src/stream.cppm" 
     "src/hash.cppm" 
     "src/type_traits.cppm" 
)

add_library(${PROJECT_NAME})

if (NH_NAMESPACE)
    string(SUBSTRING "${NH_NAMESPACE}" 0 1 firstChar)
    string(REPLACE "\"" "" RefinedString "${NH_NAMESPACE}")
    add_compile_definitions(NH_NAMESPACE=${RefinedString})
else()
    add_compile_definitions(NH_NAMESPACE=nh)
endif()


target_sources(
  ${PROJECT_NAME}
  PUBLIC
  PUBLIC FILE_SET CXX_MODULES FILES ${MODULES})

if(BUILD_TESTS)
    add_compile_definitions(ENABLE_TESTABLE_ASSERTIONS)
  add_subdirectory(tests)
endif()

set_target_properties(${PROJECT_NAME} PROPERTIES CXX_STANDARD 23 CXX_MODULE_STD 1)

