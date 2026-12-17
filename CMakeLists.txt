cmake_minimum_required(VERSION 3.20)
project(MythosClaud VERSION 0.1.0 LANGUAGES CXX)

add_executable(mythos
    src/main.cpp
)

target_compile_features(mythos PRIVATE cxx_std_17)

if(MSVC)
    target_compile_options(mythos PRIVATE /W4 /permissive-)
else()
    target_compile_options(mythos PRIVATE -Wall -Wextra -Wpedantic)
endif()
