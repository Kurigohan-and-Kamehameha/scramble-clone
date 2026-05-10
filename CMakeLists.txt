cmake_minimum_required(VERSION 3.14)
project(Scramble VERSION 0.1.0)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# --- Dependencies ---
include(FetchContent)

# GLFW (Automatically downloaded)
FetchContent_Declare(
  glfw
  GIT_REPOSITORY https://github.com/glfw/glfw.git
  GIT_TAG 3.3.8
)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_INSTALL OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(glfw)

# GLEW (Expected to be installed via: pacman -S mingw-w64-x86_64-glew)
find_package(GLEW REQUIRED)

# OpenGL
find_package(OpenGL REQUIRED)

# --- Source Files ---
file(GLOB_RECURSE SOURCE_FILELIST 
	${CMAKE_SOURCE_DIR}/src/*.c
	${CMAKE_SOURCE_DIR}/src/*.cpp)
	
file(GLOB_RECURSE HEADER_FILELIST 
	${CMAKE_SOURCE_DIR}/src/*.h
	${CMAKE_SOURCE_DIR}/src/*.hpp)

# --- Executable ---
add_executable(${PROJECT_NAME} ${HEADER_FILELIST} ${SOURCE_FILELIST})

# --- Include & Link ---
target_include_directories(${PROJECT_NAME} PRIVATE
	"${CMAKE_SOURCE_DIR}/src"
	"${CMAKE_SOURCE_DIR}/include"
    ${GLEW_INCLUDE_DIRS}
)

target_link_libraries(${PROJECT_NAME} 
    GLEW::GLEW
    glfw
    OpenGL::GL
)

# --- Asset Management ---
# Copy assets and levels to the output directory so the game can find them
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    "${CMAKE_SOURCE_DIR}/assets"
    "$<TARGET_FILE_DIR:${PROJECT_NAME}>/assets"
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    "${CMAKE_SOURCE_DIR}/levels"
    "$<TARGET_FILE_DIR:${PROJECT_NAME}>/levels"
)

# --- Testing & Library ---
include(CTest)
enable_testing()

add_library(ScrambleLib STATIC ${HEADER_FILELIST} ${SOURCE_FILELIST})
target_link_libraries(ScrambleLib GLEW::GLEW glfw OpenGL::GL)

if(EXISTS "${CMAKE_SOURCE_DIR}/tests/player.cpp")
    add_executable(TPlayer tests/player.cpp)
    target_link_libraries(TPlayer ScrambleLib)
    add_test(NAME TPlayer COMMAND TPlayer)
endif()

if(EXISTS "${CMAKE_SOURCE_DIR}/tests/missile.cpp")
    add_executable(TMissile tests/missile.cpp)
    target_link_libraries(TMissile ScrambleLib)
    add_test(NAME TMissile COMMAND TMissile)
endif()

# --- Packaging ---
set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})
include(CPack)

