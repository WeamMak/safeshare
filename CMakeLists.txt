cmake_minimum_required(VERSION 3.20)
project(SafeShare LANGUAGES CXX)

add_executable(safeshare-preview src/main.cpp)
target_compile_features(safeshare-preview PRIVATE cxx_std_20)