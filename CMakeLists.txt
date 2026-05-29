cmake_minimum_required(VERSION 3.14)

project(rpi_core VERSION 0.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(radio_driver)
add_subdirectory(ultrasonic_driver)
add_subdirectory(servo_driver)