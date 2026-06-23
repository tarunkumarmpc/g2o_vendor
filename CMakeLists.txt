cmake_minimum_required(VERSION 3.16)
project(g2o_vendor LANGUAGES C CXX)

find_package(ament_cmake REQUIRED)

option(G2O_VENDOR_BUILD_SHARED_LIBS "Build g2o as shared libraries" ON)
set(G2O_VENDOR_G2O_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/vendor/g2o" CACHE PATH
  "Path to the local g2o source tree")

if(NOT EXISTS "${G2O_VENDOR_G2O_SOURCE_DIR}/CMakeLists.txt")
  message(FATAL_ERROR
    "Could not find g2o sources at '${G2O_VENDOR_G2O_SOURCE_DIR}'. "
    "Set G2O_VENDOR_G2O_SOURCE_DIR to a valid checkout.")
endif()

set(CMAKE_POSITION_INDEPENDENT_CODE ON)

set(BUILD_SHARED_LIBS ${G2O_VENDOR_BUILD_SHARED_LIBS} CACHE BOOL
  "Build g2o shared libraries" FORCE)
set(G2O_INSTALL_CMAKE_CONFIG ON CACHE BOOL
  "Install g2o CMake package files from the vendor build" FORCE)
set(G2O_BUILD_APPS OFF CACHE BOOL "Disable g2o applications in vendor builds" FORCE)
set(G2O_BUILD_EXAMPLES OFF CACHE BOOL "Disable g2o examples in vendor builds" FORCE)
set(G2O_BUILD_BENCHMARKS OFF CACHE BOOL "Disable g2o benchmarks in vendor builds" FORCE)
set(BUILD_UNITTESTS OFF CACHE BOOL "Disable g2o unit tests in vendor builds" FORCE)
set(G2O_USE_OPENGL OFF CACHE BOOL "Disable OpenGL-dependent g2o components" FORCE)
set(G2O_USE_LOGGING OFF CACHE BOOL "Disable optional spdlog support in g2o" FORCE)

# Build only the subset needed by visual_graph_slam
set(G2O_USE_CHOLMOD ON CACHE BOOL "Enable CHOLMOD solver support" FORCE)
set(G2O_USE_CSPARSE OFF CACHE BOOL "Disable CSparse support" FORCE)

set(G2O_BUILD_SLAM2D_TYPES OFF CACHE BOOL "Disable SLAM2D types" FORCE)
set(G2O_BUILD_SLAM2D_ADDON_TYPES OFF CACHE BOOL "Disable SLAM2D addon types" FORCE)
set(G2O_BUILD_DATA_TYPES OFF CACHE BOOL "Disable SLAM2D data types" FORCE)
set(G2O_BUILD_SCLAM2D_TYPES OFF CACHE BOOL "Disable SCLAM2D types" FORCE)

set(G2O_BUILD_SLAM3D_TYPES ON CACHE BOOL "Enable SLAM3D types" FORCE)
set(G2O_BUILD_SLAM3D_ADDON_TYPES OFF CACHE BOOL "Disable SLAM3D addon types" FORCE)
set(G2O_BUILD_SBA_TYPES ON CACHE BOOL "Enable SBA types" FORCE)
set(G2O_BUILD_ICP_TYPES OFF CACHE BOOL "Disable ICP types" FORCE)
set(G2O_BUILD_SIM3_TYPES OFF CACHE BOOL "Disable SIM3 types" FORCE)

add_subdirectory(
  "${G2O_VENDOR_G2O_SOURCE_DIR}"
  "${CMAKE_CURRENT_BINARY_DIR}/g2o-build"
)

configure_file(
  cmake/g2o_vendor-extras.cmake.in
  "${CMAKE_CURRENT_BINARY_DIR}/g2o_vendor-extras.cmake"
  @ONLY
)

ament_package(CONFIG_EXTRAS "${CMAKE_CURRENT_BINARY_DIR}/g2o_vendor-extras.cmake")