cmake_minimum_required(VERSION 3.16)
project(Lumi-voicehelper)

add_executable(Lumi-voicehelper main.cpp)

target_include_directories(Lumi-voicehelper PRIVATE libs/tinylogger/tinylogger.hpp)