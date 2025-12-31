cmake_minimum_required(VERSION 3.10)

# Nombre del proyecto
project(HelloWorld)

# Especificar el estándar de C++
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Añadir el ejecutable
add_executable(hello main.cpp)
