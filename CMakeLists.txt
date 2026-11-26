cmake_minimum_required(VERSION 3.16)
project(reblivion CXX)

# The game library (Quake II rerelease game API 2023, with its client game) for engines other than KEX that run the
# rerelease's game code (FTEQW on Android); Windows builds use game.sln.
#
# fmt and jsoncpp: the parent project's targets when it has them (fmt::fmt, jsoncpp), else installed packages.
set(REB_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src")

file(GLOB_RECURSE REB_SOURCES CONFIGURE_DEPENDS "${REB_DIR}/*.cpp")

if(NOT TARGET fmt::fmt)
    find_package(fmt REQUIRED)
endif()
if(NOT TARGET jsoncpp)
    find_package(jsoncpp REQUIRED)
    add_library(jsoncpp ALIAS JsonCpp::JsonCpp)
endif()

add_library(reblivion SHARED ${REB_SOURCES})
target_compile_features(reblivion PRIVATE cxx_std_17)
set_target_properties(reblivion PROPERTIES CXX_EXTENSIONS OFF CXX_VISIBILITY_PRESET hidden VISIBILITY_INLINES_HIDDEN ON)
target_include_directories(reblivion PRIVATE "${REB_DIR}")
target_compile_definitions(reblivion PRIVATE KEX_Q2_GAME KEX_Q2GAME_EXPORTS KEX_Q2GAME_DYNAMIC NO_FMT_SOURCE)
target_compile_options(reblivion PRIVATE -Wno-unknown-warning-option -Wno-class-memaccess -Wno-narrowing -Wno-sign-compare
    -Wno-nontrivial-memcall)
target_link_libraries(reblivion PRIVATE fmt::fmt jsoncpp)
