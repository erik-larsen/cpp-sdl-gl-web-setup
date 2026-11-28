# cpp-sdl-gl-web-setup
*Setup C/C++, SDL, and OpenGLES for building apps to run on the web and native Mac, Windows, and Linux too.*

## Mac

```bash
: Install Apple Developer Command Line Tools
xcode-select --install

: Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

: Install SDL2
brew install SDL2
brew install SDL2_image

: Install OpenGLES
git clone https://github.com/erik-larsen/opengl-for-mac.git

: Edit /path/to/opengl-for-mac and add these lines to ~/.zshrc
export OGL_FOR_MAC=/path/to/opengl-for-mac
export DYLD_FALLBACK_LIBRARY_PATH=$OGL_FOR_MAC/lib
```

## Windows

First, install MSYS from cmd.exe:

```bash
: Install MSYS2
winget install MSYS2.MSYS2
setx PATH "%PATH%C:\msys64\clang64\bin"
```

Then, open MSYS2 **CLANG64** shell and run:

```bash
: Update packages
pacman -Syu

: Install git
pacman -S git

: Install clang (C/C++)
pacman -S base-devel mingw-w64-clang-x86_64-toolchain

: Install SDL2
pacman -S mingw-w64-clang-x86_64-SDL2
pacman -S mingw-w64-clang-x86_64-SDL2_image
```

## Linux

Tested on Debian 11.3 and Ubuntu 24.04:

```bash
: Update packages
sudo apt update

: Install git
sudo apt install git

: Install clang (C/C++)
sudo apt install build-essential clang

: Install SDL2
sudo apt install libsdl2-dev libsdl2-image-dev
```

## Web

Install and activate [Emscripten](https://emscripten.org/docs/getting_started/downloads.html):

```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest

: add this to your ~/.zshrc or ~/.bashrc
source ./emsdk_env.sh
```
