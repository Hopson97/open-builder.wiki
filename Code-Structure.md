This article will explain what each folder (And some files) do, and how it all fits together.

# Overview

| Folder                                                                              | Explanation                                                                                                                  |
|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| [cmake_modules](https://github.com/Hopson97/open-builder/tree/master/cmake_modules) | This is just where FindSFML.cmake lives, which is for building the project (indirectly with cmake)                           |
| [deps](https://github.com/Hopson97/open-builder/tree/master/deps)                   | Dependencies, where some third-party libraries live such as  enet(networking library) and  glad (opengl loader) can be found |
| [res](https://github.com/Hopson97/open-builder/tree/master/res`)                    | Resources for the game, such as textures, sounds, etc     
|[scripts](https://github.com/Hopson97/open-builder/tree/master/scripts)|.bat and .sh files for convenience, such as `build.sh` for running cmake and building the code|
|[shaders](https://github.com/Hopson97/open-builder/tree/master/shaders)| OpenGL Shaders|
|[src](https://github.com/Hopson97/open-builder/tree/master/src)| Project source code|
|[tests](https://github.com/Hopson97/open-builder/tree/master/tests)| Catch2 Unit Tests|

`cmake_modules` - This is just where FindSFML.cmake lives, which is for building the project (indirectly with cmake)

`deps` - Dependencies, where some third-party libraries live such as `enet` (networking library) and `glad` (opengl loader) can be found

`res` - Resources for the actual game, such as textures, sounds, etc

`scripts` - Random .bat and .sh files for convenience, such as `build.sh` for running cmake and building the code

`shaders` - OpenGL shaders

`src` - Source code for the project

`tests` - Catch2 unit tests

