cmake_minimum_required (VERSION 3.17)


if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE "Release" CACHE STRING
      "Choose the type of build, options are: Debug Release
RelWithDebInfo MinSizeRel."
      FORCE)
endif(NOT CMAKE_BUILD_TYPE)

project (radp)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS -pthread)
# set(CMAKE_CXX_FLAGS -std=c17)


include_directories("/usr/local/include")
include_directories("/usr/include")
include_directories("../orpp")

add_executable(radp main.cpp)


