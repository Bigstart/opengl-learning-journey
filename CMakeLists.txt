cmake_minimum_required(VERSION 3.15)
project(LearnOpenGL)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 你的绝对路径（或保留环境变量写法）
set(OPENGL_INCLUDE_DIR "D:/OpenGL/includes")
set(OPENGL_LIB_DIR "D:/OpenGL/lib")

include_directories(${OPENGL_INCLUDE_DIR})
link_directories(${OPENGL_LIB_DIR})

# ==========================================
# 重点在这里：把 glad.c 加进去一起编译！
# ==========================================
add_executable(OpenGLDemo 
    src/main.cpp
    src/glad.c          # 加上这一行，让 VS 编译 glad 的源码
)

target_link_libraries(OpenGLDemo
    glfw3
    opengl32
    gdi32
    user32
    shell32
)