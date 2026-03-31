cmake_minimum_required(VERSION 3.10)
project(livox_msg)

add_library(livox_msg INTERFACE)

target_include_directories(livox_msg INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

# Install header files
install(DIRECTORY include/
    DESTINATION include
)

# Install target and export it
install(TARGETS livox_msg
    EXPORT livox_msg-targets
    INCLUDES DESTINATION include
)

# Create and install the package configuration files
include(CMakePackageConfigHelpers)
write_basic_package_version_file(
    "livox_msg-config-version.cmake"
    VERSION 1.0.0
    COMPATIBILITY AnyNewerVersion
)

configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/livox_msg-config.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/livox_msg-config.cmake"
    INSTALL_DESTINATION lib/cmake/livox_msg
)

install(EXPORT livox_msg-targets
    FILE livox_msg-targets.cmake
    NAMESPACE livox_msg::
    DESTINATION lib/cmake/livox_msg
)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/livox_msg-config.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/livox_msg-config-version.cmake"
    DESTINATION lib/cmake/livox_msg
)
