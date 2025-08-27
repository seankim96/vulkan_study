cmake_minimum_required(VERSION 3.10)
project(VulkanProject)

set(CMAKE_CXX_STANDARD 20)

find_package(Vulkan REQUIRED)
find_package(glfw3 REQUIRED)

add_executable(vulkan_project src/main.cpp)

target_link_libraries(vulkan_project
    ${Vulkan_LIBRARIES}
    glfw
    GL
    m
    X11
    pthread
    Xi
    Xrandr
    dl
)
