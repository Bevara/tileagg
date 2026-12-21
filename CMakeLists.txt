cmake_minimum_required(VERSION 3.7)
project(Filters)

include(filters.cmake)

add_definitions(-fpic)

set(CMAKE_BUILD_TYPE Release)

SET(TILEAGG_SRC
        ${CMAKE_CURRENT_SOURCE_DIR}/tileagg.c
)

SET(TILEAGG_INC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

add_filter(tileagg
        "${TILEAGG_SRC}"
        ""
        []
        ""
        "${TILEAGG_INC}"
        ""
        "1")
