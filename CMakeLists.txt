cmake_minimum_required(VERSION 3.10)

project(CommandPattern)

set(CMAKE_CXX_STANDARD 17)

enable_testing()

add_executable(command_app
    src/webpage_button.cpp
)

install(TARGETS command_app
        DESTINATION bin)

add_subdirectory(tests)

set(CPACK_GENERATOR "DEB")
set(CPACK_PACKAGE_NAME "command-pattern")
set(CPACK_PACKAGE_VERSION "1.0")
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "student")

include(CPack)