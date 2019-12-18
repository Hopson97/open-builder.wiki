This article will explain what each folder (And some files) do, and how it all fits together.

# Overview

`cmake_modules` - This is just where FindSFML.cmake lives, which is for building the project (indirectly with cmake)

`deps` - Dependencies, where some third-party libraries live such as `enet` (networking library) and `glad` (opengl loader) can be found

`res` - Resources for the actual game, such as textures, sounds, etc

`scripts` - Random .bat and .sh files for convenience, such as `build.sh` for running cmake and building the code

`shaders` - OpenGL shaders

`src` - Source code for the project

`tests` - Catch2 unit tests

