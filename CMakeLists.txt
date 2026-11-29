cmake_minimum_required(VERSION 3.20)
project(SafeShare LANGUAGES CXX)

add_executable(<target> <source>)
target_compile_features(<target> PRIVATE <feature>)