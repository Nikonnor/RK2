find_package(GTest REQUIRED)

add_executable(command_test
    test_command.cpp
)

target_link_libraries(command_test
    GTest::gtest
    GTest::gtest_main
)

include(GoogleTest)

gtest_discover_tests(command_test)
