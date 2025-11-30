cmake_minimum_required(VERSION 3.12)

project(libsqlite3 VERSION 3.51.1)

option(LIBSQLITE3_BUILD_SHELL "build sqlite3 shell" OFF)

if(${BUILD_SHARED_LIBS})
    add_library(sqlite3 SHARED
        ${PROJECT_SOURCE_DIR}/src/sqlite3.c
    )
else()
    add_library(sqlite3 STATIC
        ${PROJECT_SOURCE_DIR}/src/sqlite3.c
    )
endif()

target_include_directories(sqlite3
    PUBLIC
        ${PROJECT_SOURCE_DIR}/include
)

if(${LIBSQLITE3_BUILD_SHELL})
    add_executable(sqlite3_shell
        ${PROJECT_SOURCE_DIR}/src/shell.c
    )
    target_include_directories(sqlite3_shell
        PRIVATE
            ${PROJECT_SOURCE_DIR}/include
    )
    target_link_libraries(sqlite3_shell
        sqlite3
    )
    set_target_properties(sqlite3_shell PROPERTIES
        OUTPUT_NAME "sqlite3"
    )
endif()
