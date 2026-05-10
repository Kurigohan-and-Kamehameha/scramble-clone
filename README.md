# 🚀 Scramble Clone

A clone of the classic arcade game "Scramble" built in C++ using OpenGL, GLFW, and GLEW. This project was originally created as a University Project.

## Prerequisites

To build and run this project, you will need the following installed on your system:
- **CMake** (version 3.14 or higher)
- **C++ Compiler** with C++20 support (e.g., GCC/MinGW, MSVC)
- **GLEW**: If you are using MinGW/MSYS2 on Windows, you can install it via: `pacman -S mingw-w64-x86_64-glew`
- **OpenGL**: Typically included with your OS and graphics drivers.
*(Note: GLFW is automatically fetched and built by CMake during the configuration step).*

## Building the Project

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/your-username/scramble-clone.git
   cd scramble-clone
   ```

2. Create a build directory and run CMake to configure the project:
   ```bash
   mkdir build
   cd build
   cmake ..
   ```

3. Compile the game:
   ```bash
   cmake --build .
   ```

## Running the Game

After a successful build, you can run the executable from the project root:

```bash
# Windows
.\build\Scramble.exe

# Linux / macOS
./build/Scramble
```

## Screenshots

![Shooting Rockets](screenshots/scramble_pic_1.png)
![Destroying Enemys](screenshots/scramble_pic_2.png)
![Shooting Laser](screenshots/scramble_pic_3.png)
![Player dying](screenshots/scramble_pic_4.png)
