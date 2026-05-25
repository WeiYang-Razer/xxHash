cmake_minimum_required(VERSION 3.16)

file(READ "${CMAKE_CURRENT_SOURCE_DIR}/wyvrn.json" _wyvrn_json)
string(REGEX MATCH "\"version\"[ \t]*:[ \t]*\"([0-9]+\\.[0-9]+\\.[0-9]+)\\.[0-9]+\"" _ "${_wyvrn_json}")
project(xxHash VERSION "${CMAKE_MATCH_1}" LANGUAGES C)

set(XXHASH_BUNDLED_MODE OFF CACHE BOOL "" FORCE)
set(XXHASH_BUILD_XXHSUM OFF CACHE BOOL "" FORCE)

add_subdirectory(cmake_unofficial)
